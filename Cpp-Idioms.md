https://www.ibm.com/support/knowledgecenter/SSLTBW_2.4.0/com.ibm.zos.v2r4.cbclx01/template_argument_deduction.htm

# Manage `std::unique_ptr` in `std::array`.

```
#include <iostream>
#include <utility>
#include <vector>
#include <array>
#include <string>
#include <memory>

using std::string;
using std::cout;
using std::endl;
using std::array;
using std::unique_ptr;
using std::make_unique;

class Simple
{
private:
    string name_;

public:
    Simple(string name) : name_(name) {
        cout << "Made: " << name_ << endl;
    }

    void say() {
        cout << "Saying: " << name_ << endl;
    }

    ~Simple() {
        cout << "Freed: " << name_ << endl;
    }
};

int main( int argc, char* argv[] )
{
    array <unique_ptr<Simple>, 2> a;
    {
        if ( a[0] == nullptr )
            cout << "Slot empty" << endl;

        a[0] = nullptr;
        a[0] = std::move(make_unique<Simple>("allocated_wimple"));
        if (a[0] != nullptr)
            cout << "Slot not empty" << endl;
        a[0]->say();
        a[0] = nullptr;

        if (a[0] == nullptr)
            cout << "Slot empty" << endl;
    }

    {
        if (a[0] == nullptr)
            cout << "Slot empty" << endl;

        a[0] = nullptr;
        a[0] = std::move(make_unique<Simple>("allocated_wimple2"));
        a[0]->say();
        a[0] = nullptr;

        if (a[0] == nullptr)
            cout << "Slot empty" << endl;
    }

    return 0;
}

```

# Implementing pimple

See https://stackoverflow.com/questions/9954518/stdunique-ptr-with-an-incomplete-type-wont-compile 
Important point is the destructor in the host class.  This must not be implemented inline.

# Getting the keys from a hash table

```
template<typename K, typename V>
auto getKeys(const std::unordered_map<K, V>& map) -> std::unordered_set<K>
{
    std::unordered_set<K> result;

    for (const auto& k : map) {
        result.insert(k.first);
    }

    return result;
}
```

# Allow that a type is used as a hash_table key
```
    template<> struct std::less<TheType>
    {
        bool operator() (const TheType& lhs, const TheType& rhs) const
        {
            return lhs.value() < rhs.value();
        }
    };
```

# Pass value between threads

See https://cpppatterns.com/patterns/pass-values-between-threads.html

# enable_if

See https://www.fluentcpp.com/2018/05/18/make-sfinae-pretty-2-hidden-beauty-sfinae/
Chaining: https://stackoverflow.com/questions/45502322/default-template-specialization-with-multiple-conditions/45571010


