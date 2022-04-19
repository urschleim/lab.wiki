# What is xslt?

A language for transforming

* XML to XML and
* XML to any other format.


# XSLT Specifications
XSLT comes in the versions

* Apache Xalan -- Xalan is part of the JDK. So this is a good reason to use it, since no further dependencies are required.  The downside is that Xalan does not support XSLT 2.0, so sometimes workarounds are needed.
* Saxon -- Saxon supports XSLT 2.0, and is OpenSource (with some features stripped versus the commercial version).


# Principles of XSLT
The XSLT processor uses a stylesheet to transform a source document into a target document.

# Important functions / Tricks
This is the actual cookbook.


## Terminate excution of stylesheet

xsl:message can be used to terminate stylesheet processing with an exception. See parameter 'terminate'. 


## Validate parameter availability
```
<xsl:template name="tplGenerateProtocol">
<xsl:param name="pOriginalProtocolVersion"/>
    
<xsl:if test="0 = string-length($pOriginalProtocolVersion)" >
  <xsl:message terminate="true">Empty argument $pOriginalProtocolVersion</xsl:message>
   </xsl:if>
      ...
</xsl:template>
```

## Concatenate strings with delimiter character

Demonstrates Scheme-like recursive processing using _car_ and _cdr_. Works with XSLT 1.0 and Xalan as contained in the standard JDK.

```
    <xsl:template name="tplConcatImpl">
      <xsl:param 
        name="pCar" />
      <xsl:param 
          name="pCdr" />
      <xsl:param 
          name="pChar"
          select="string( ' ' )" />
    
      <xsl:choose>
        <xsl:when test="count($pCdr) &gt; 0">
        <xsl:message>choose a: <xsl:value-of select="count( $pCdr )"/></xsl:message>
        <xsl:call-template name="tplConcatImpl">
          <xsl:with-param name="pCar" select="concat( $pCar, $pChar , $pCdr[1] )" />
          <xsl:with-param name="pCdr" select="$pCdr[ not( position() = 1 ) ]" />
          <xsl:with-param name="pChar" select="$pChar" />
        </xsl:call-template>
        </xsl:when>
        <xsl:otherwise>
        <xsl:message>choose b: <xsl:value-of select="count( $pCdr )"/></xsl:message>
          <xsl:value-of select="$pCar"/>
        </xsl:otherwise>
        </xsl:choose>
    </xsl:template>
    
    <xsl:template name="tplConcat">
      <xsl:param 
        name="pStrings" />
      <xsl:param 
          name="pChar"
          select="'+'" />
      <xsl:call-template name="tplConcatImpl">
        <xsl:with-param name="pCar" select="$pStrings[1]" />
        <xsl:with-param name="pCdr" select="$pStrings[not(position() = 1)]" />
        <xsl:with-param name="pChar" select="$pChar" />
      </xsl:call-template>
    </xsl:template>
```
