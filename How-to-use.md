The library is available from the Central Repository and requires two simple steps to setup.

`<dependency>`<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;`<groupId>com.dkiriusin</groupId>`<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;`<artifactId>combinatorius</artifactId>`<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;`<version>1.0.58</version>`<br/>
`</dependency>`<br/>

1) Regster new servlet in `web.xml` to handle `/combo/*` requests.

`<servlet>`<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;`<servlet-name>Combinatorius</servlet-name>`<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;`<servlet-class>com.dkiriusin.combinatorius.CombinatoriusServlet</servlet-class>`<br/>
`</servlet>`<br/>
`<servlet-mapping>`<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;`<servlet-name>Combinatorius</servlet-name>`<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;`<url-pattern>/combo/*</url-pattern>`<br/>
`</servlet-mapping>`<br/>

2) Create `combinatorius.properties` file and place it in the Classpath (@see below).


***


# In-depth

With Tomcat it can be achieved by updating `common.loader` in `catalina.properties`. 

Linux Ubuntu 12.04 LTS:

`$ view /etc/tomcat7/catalina.properties`

Before:

`common.loader=${catalina.base}/lib,${catalina.base}/lib/*.jar,${catalina.home}/lib,${catalina.home}/lib/*.jar,/var/lib/tomcat7/common/classes,/var/lib/tomcat7/common/*.jar`

After:

`common.loader=${catalina.base}/lib,${catalina.base}/lib/*.jar,${catalina.home}/lib,${catalina.home}/lib/*.jar,/var/lib/tomcat7/common/classes,/var/lib/tomcat7/common/*.jar,${catalina.base}/combinatorius-conf`

Create new directory accordingly:

`$ mkdir /var/lib/tomcat7/combinatorius-conf`

And copy `combinatorius.properties` into it.

`#---------------------#`<br/>
`# required properties #`<br/>
`#---------------------#`<br/>
<br/>
`# root CSS directory`<br/>
`prop.css.dir = /var/lib/tomcat7/webapps/my_project/css`<br/>
`# cached CSS directory`<br/>
`prop.css.cache.dir = /var/lib/tomcat7/webapps/my_project/css_cache`<br/>
`# root JS directory`<br/>
`prop.js.dir = /var/lib/tomcat7/webapps/my_project/js`<br/>
`# cached JS directory`<br/>
`prop.js.cache.dir = /var/lib/tomcat7/webapps/my_project/js_cache`<br/>
<br/>
`#---------------------#`<br/>
`# optional properties #`<br/>
`#---------------------#`<br/>
<br/>
`# themes root directory`<br/>
`prop.themes.dir = /var/lib/tomcat7/webapps/my_project/themes`<br/>
`# Cache-Control: s-maxage directive (31536000 by default)`<br/>
`prop.s-maxage = 31536000`<br/>
`# Cache-Control: max-age directive (31536000 by default)`<br/>
`prop.max-age = 31536000`<br/>
`# Enables gzip compression (true by default)`<br/>
`prop.isCompressionEnabled = true`<br/>
`# Enables YUI compressor (true by default)`<br/>
`prop.isYUICompressorEnabled = true`<br/>
`# Insert line breaks in output after the specified column number (-1 by default)`<br/>
`prop.YUI.CSSCompressor.linebreakpos = -1`<br/>
`# Splits long lines after a specific column (100 by default)`<br/>
`prop.YUI.JavaScriptCompressor.linebreak = 100`<br/>
`# Minify only, do not obfuscate (false by default)`<br/>
`prop.YUI.JavaScriptCompressor.nomunge = false`<br/>
`# verbose output (false by default)`<br/>
`prop.YUI.JavaScriptCompressor.verbose = false`<br/>
`# Preserve unnecessary semicolons (such as right before a '}') (false by default)`<br/>
`prop.YUI.JavaScriptCompressor.preserveAllSemiColons = true`<br/>
`# Disable all the built-in micro optimizations (true by default)`<br/>
`prop.YUI.JavaScriptCompressor.disableOptimisations = true`<br/>
`# Define files to be omitted of minification ('.*\.min\.(js|css)$' by default)`<br/>
`prop.YUI.OmitFilesFromMinificationRegEx = .*\.min\.(js|css)$`<br/>

Combinatorius reads all CSS and JavaScript resources from `prop.css.dir` and `prop.js.dir` directories recursively in alphabetic order. Minified and compressed content sent back to client with all necessary HTTP headers set. Resources corresponding to the regular expression `prop.YUI.OmitFilesFromMinificationRegEx` are not minified.

## CSS themes support

CSS theme represents `prop.themes.dir` sub-directory with one or more CSS resources. For example `prop.themes.dir/green/theme.css`. The name of the theme must match the name of the sub-directory and can be transmitted via `theme` URL parameter or `combinatorius.theme` Cookies value.

`/combo/&type=css&theme=green`

## Transmitting additional resources via URL

It might be useful with rarely used resources that should not be included in to main "assembly" by default.

`/combo/&type=js&resources=extra_js/extra1.js,extra_js/extra2.js`

## JSP tag

It is recommended to use JSP tag in order to generate a valid Combinatorius URL. One tag for CSS and one for JavaScript respectively. The only mandatory attributes are `type` and `path`.

`<%@ taglib uri="https://github.com/deniskiriusin/combinatorius" prefix="cb" %>`<br/>
<br/>
`<cb:combo type="css" path="/combo">`<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<jsp:attribute name="theme">blue</jsp:attribute>`<br/>
  &nbsp;&nbsp;&nbsp;&nbsp;`<jsp:attribute name="csv_resources">extra_css/extra1.css,extra_css/extra2.css</jsp:attribute>`<br/>
`</cb:combo>`<br/>
<br/>
`<cb:combo type="js" path="${path}"></cb:combo>`<br/>

Using JSP tag also benefits from static web resources versioning for aggressive caching (cache busting) related problems.

`/combo/&type=js&v=1465737376000`