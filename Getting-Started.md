### Setup Instructions 
* Unzip the contents of Catalog import module and put the contents of the folders in relevant folders in your magento instance.
* To start importing visit Catalog -> Catalog Import from the backend</li>
* Read the instructions [herein](https://github.com/globalera/Magento-Catalog-Import#magento-catalog-import) for further setup and usage details.

### Requirements
* Magento version 1.9.0.1 or higher
* Supported Operating Systems:
 * Linux x86, x86-64
* PHP Compatibility:
 * 5.2.13 - 5.5.30
* Required PHP extensions:
 * PDO_MySQL
 * simplexml
 * mcrypt
 * hash
 * GD
 * DOM
 * iconv
 * curl
* Recommended settings
 * Safe_mode off
 * Memory_limit no less than 512Mb (preferably 1024)
 * max_execution_time to 3600 (This may be required to increase based on the size of the xml and time it may take to import)