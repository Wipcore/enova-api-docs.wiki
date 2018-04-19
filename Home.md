<!-- WIKIDOC CONFIG
--filename Enova_Web_API_Documentation.pdf
--dpi 300
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 10
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 1em; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 3em; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 0.8em; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 2em; }
	h2 { margin-top: 3ex; font-size: 1.4em; }
	h3 { margin-top: 3ex; font-size: 1.2em; }
  pre { font-size: 1.1em; }

	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- the following WIKIDOC comments are optional -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>Enova Web API</b> Documentation<br><span class='generated'>generated from github wiki: ###_WIKIDOC_GENDATE_###</span></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 2em;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of wikidoc config section -->


![Wipcore](https://github.com/Wipcore/enova-api-docs/blob/master/wipLogo.png)
# eNova API  
     
## Overview
This document is the primary documentation of the Enova API, up to beta2 (2017-11-14). This current version supports creating, updating and querying for most sorts of Enova objects.

### Purpose
The purpose of the API is to provide an easy way to work with the Enova system. The API works as a RESTful web service that receives and answers in JSON. Compared to previous methods of accessing Enova (including in-process and .NET remoting), there are several advantages with using this API. First among them is that working through the API to build ecommerce websites separates the logic of ecommerce from the presentation, and lets these different parts be developed independently. Thus the same logic (through API-calls) can be reused for integration, administration, for building mobile clients and for any other purpose. Additionally, the API can load objects into memory once for faster processing and then serve them to any and all clients, which allows the clients to restart independently and quickly. Finally, the Enova API can be scaled to serve a specific load without affecting other parts of the system.   

In short the API is meant to provide
- Low coupling to other systems.
- Support for many different type of clients.
- High scalability.

### Technology
Enova API is built upon
- Enova 6.4
- [ASP .NET Core 2.0](https://docs.microsoft.com/en-us/aspnet/core/getting-started)
- [Autofac 4.6](https://github.com/autofac/Autofac)
- [MVC 6.0](https://www.asp.net/mvc)
- [NLog 4.4](http://nlog-project.org/)
- [Swashbuckle 1.0](https://github.com/domaindrivendev/Swashbuckle)