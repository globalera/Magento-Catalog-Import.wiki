<strong>
<ol>
<li>Unzip the contents of Catalog import module and put the contents of the folders in relevant folders in your magento instance.</li>
<li>Put the xml file you want to import in the magento root.</li>
<li>Open the file located in <strong>app/design/frontend/default/default/template/customimport/customimport.phtml </strong>and look for<strong> line# 23</strong>. Replace the filename with the file you have put in magento root as in Step 3 or alternatively you may change your filename as per defined in the phtml file.</li>
<li>Run the URL e.g. http://www.yourdomainname.com/customimport</li>
</ol>
<p><strong>Requirements</strong></p>
<p>1. Magento version 1.7.0.2 installed&nbsp;</p>
<p>2. Supported Operating Systems:</p>
<ul>
<li>Linux x86, x86-64</li>
</ul>
<p>3. Supported Web Servers:</p>
<ul>
<li>&nbsp;&nbsp;&nbsp; Apache 1.3.x</li>
<li>&nbsp;&nbsp;&nbsp; Apache 2.0.x</li>
<li>&nbsp;&nbsp;&nbsp; Apache 2.2.x</li>
</ul>
<p>4. PHP Compatibility:</p>
<ul>
<li>&nbsp;&nbsp;&nbsp; 5.2.13 - 5.3.15</li>
<li>&nbsp;&nbsp;&nbsp; Required extension
<ul>
<li>PDO_MySQL</li>
<li>simplexml</li>
<li>mcrypt</li>
<li>hash</li>
<li>GD</li>
<li>DOM</li>
<li>iconv</li>
<li>curl</li>
<li>SOAP (if Webservices API is to be used)</li>
</ul>
</li>
<li>Safe_mode off</li>
<li>Memory_limit no less than 512Mb (preferably 1024)</li>
<li>max_execution_time to 3600 (This may be required to increase based on the size of the xml and time it may take to import)</li>
<li>Server - hosting - setup:
<ul>
<li>Ability to run scheduled jobs (crontab) with PHP 5</li>
<li>Ability to override options in .htaccess files&nbsp;&nbsp;</li>
</ul>
</li>
</ul>