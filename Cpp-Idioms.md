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
Belongs to above;  Implement a choice/switch-case system based on template specialization: https://stackoverflow.com/a/45506923/1211781

# Lambda capture, promise
Actually the code does not use a lambda capture.  This has to be worked into the promise stuff.

```
#include <vector>
#include <thread>
#include <future>
#include <numeric>
#include <iostream>
#include <chrono>

void donaldian(
    std::promise<int> accumulate_promise)
{
    std::this_thread::sleep_for(std::chrono::seconds(10));
    accumulate_promise.set_value(313);  // Notify future
}

// Effective Modern C++, Myers, Item 32
// https://stackoverflow.com/questions/41325897/how-to-pass-stdpromise-into-a-thread-by-stdmove-or-by-stdshared-ptr

#define THREAD 0

int main()
{
    std::promise<int> donaldian_promise;
    std::future<int> accumulate_future = donaldian_promise.get_future();
#if THREAD
    std::thread work_thread(donaldian,
        std::move(donaldian_promise));
#else
    donaldian(std::move(donaldian_promise));
#endif

    std::cout << "result=" << accumulate_future.get() << '\n';

#if THREAD
    work_thread.join();  // wait for thread completion
#endif

    return 0;
}
```

# recursive vs iterative template expansion

```
template<typename R, size_t I = 0, typename Func, typename ...Ts>
typename std::enable_if<I == sizeof...(Ts), std::array<R, sizeof...(Ts)>>::type
map_tuple(std::tuple<Ts...>&, Func) {
    std::array<R, sizeof...(Ts)> result;
    return result;
}

template<typename R, size_t I = 0, typename Func, typename ...Ts>
typename std::enable_if<I != sizeof...(Ts), std::array<R, sizeof...(Ts)>>::type
map_tuple(std::tuple<Ts...>& tpl, Func func) {
    std::array<R, sizeof...(Ts)> result =
        map_tuple<R, I + 1>(tpl, func);
    result[I] =
        func(std::get<I>(tpl));
    return result;
}

template<typename R, typename T, typename Func, int ... I>
auto map_tuple_2_(T& tpl, Func func, std::integer_sequence<int, I...> ) {
    std::array<R, sizeof ... (I)> result{
        func(std::get<I>(tpl)) ... 
    };

    return result;
}

template<typename R, typename T, typename Func>
auto map_tuple_2(T& tpl, Func func) {
    constexpr auto integer_sequence = 
        std::make_integer_sequence<int, std::tuple_size_v<T>>{};

    return map_tuple_2_<R>( tpl, func, integer_sequence );
}
```

# `std::array` initialisation with size deduction

The operation below can be used for C++ versions prior to C++17, that is, C++14 (and C++11) to initialise an array.  The implementation uses Lisp-style parameters, the first parameter is used for the list type detection and is included then with the remaining parameters in the initialisation list. 

```
/**
 * Create an initialised array from the passed arguments.
 */
template <typename T, typename ... E>
constexpr auto make_array(T car, E ... cdr) -> std::array<T, 1 + sizeof...(E)> {
    return std::array<T, 1 + sizeof...(E)>{ car, cdr ... };
}

constexpr auto magic_integers = make_array(
    313,
    121,
    1103 );
```

Beginning with C++17 `std::array`s can be initialized out of the box:

```
inline constexpr std::array magic_integers {
    313,
    121,
    1103 };
```
