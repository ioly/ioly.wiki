#Introduction 

It´s realy easy to write your own recipe.

1. fork ioly master branch ([Contributing to the ioly Cookbook](https://github.com/ioly/ioly/wiki/Contributing-to-the-ioly-cookbook))
2. create vendor directory (if not exists)
3. create recipe file
4. send pull request


##Example
``` json
  {
      "name": "PayPal",
      "vendor": "oxid",
      "type": "oxid",
      "license": "GNU",
      "desc": {
        "en": "PayPal payment method for checkout.",
        "de": "PayPal als Zahlart."
     },
      "tags": [
          "frontend",
          "paypal",
          "payment",
          "checkout"
      ],
      "versions": {
          "3.2.1": {
              "project": "https://github.com/OXID-eSales/paypal/tree/v3.2.1",
              "url": "https://github.com/OXID-eSales/paypal/archive/v3.2.1.zip",
              "supported": [
                  	"4.9",
                  	"4.8",
                  	"4.7"
              ],
              "mapping": [
              	{
                  	"src": "source/modules/oe/",
                  	"dest": "modules/oe/"
              	}
              ]
          }
      }
  }
```


##Documentation
Key | Value | Type | Description
--- | --- | --- | ---
name | PayPal | string | Module name
vendor | oxid | string | Vendor name (= vendor directory name, lowercase, one word)
type | oxid | string | Application type
license | GNU | string | License type
desc | "en": "modul description" | array | Module description
tags | frontend, paypal, payment, checkout | array | Module tags
versions | 3.2.1 | arrray | Module versions (see table below)


### Module versions
Key | Value | Type | Description
--- | --- | --- | ---
project | https://github.com/OXID-eSales/paypal/tree/v3.2.1 | string | Project / module url
url | https://github.com/OXID-eSales/paypal/archive/v3.2.1.zip | string | Source file url
supported | 4.9, 4.8, 4.7 | array | Support application versions
mapping | | array | Firectory / file mappgins  (see table below)


### Directory / file mappings
Key | Value | Type | Description
--- | --- | --- | ---
src | source/modules/oe/ | string | Source directory / file (recursive)
dest | modules/oe/ | string | Destination directory / file


### Hooks (optional)
Key | Value | Type | Description
--- | --- | --- | ---
preinstall | | array | before / during module download
 | type | str | alert OR overlay
 | messsage | str | your notification message
 | link | str | information url
postinstall | | array | after module download
 | type | str | alert OR overlay
 | messsage | str | your notification message
 | link | str | information url

##Commercial modules
Starting with ioly core 1.9.0, you can also add commercial modules which require a license to download / install.
All you have to do is use the value "Commercial" for the key "license" in your JSON file:

``` json
"license": "Commercial",
```

Then, the ioly core will look for an "auth/" folder in the same directory as ioly.php and scan for "VENDORNAME.json" (e.g. "shoptimax.json"). If such a file is found, the ioly core will read the auth information that is required for the package and try to use it for downloading the requested package. A sample auth JSON file looks like this:

``` json
{
  "vendor": "shoptimax",
  "modules": [
    {
      "name": "smxlogger",
      "type": "oxid",
      "auth": {
        "type": "basic",
        "username": "client1",
        "password": "secret1"
      },
      "alt_url": ""
    },
    {
      "name": "smxtools",
      "type": "oxid",
      "auth": {
        "type": "token",
        "tokenname": "private_token",
        "tokenvalue": "secret2"
      },
      "alt_url": ""
    },
    {
      "name": "shoptifind",
      "type": "oxid",
      "auth": {
        "type": "header",
        "headername": "X-SECRET",
        "headervalue": "secret3"
      },
      "alt_url": "http://www.shoptifind.de/secret_folder_12345/protected_download.zip"
    }
  ]
}
```

As you can see, you can use three different auth types, "basic", "token" or "header". "Basic" auth should be pretty clear, for "token" auth, the parameter and value will be appended to the package URL, e.g. http://www.myvendor.de/downloads/cool-package.zip?private_token=secret2 in the example above. 
For "header" auth, the specified header values will be set for the download request.
You can also specifiy an alternative ULR for the package in the auth JSON file, so you can change the original download URL from your package recipe (e.g. if you do not want to include the final download URL in the public ioly recipe).

So, as a vendor, you can just send your customer a custom "vendor_name.json" file, containing auth information / login data for the modules the customer has bought, and the customer can copy this license file to the "auth/" subfolder in the ioly directory. The implementation how the download is handled / secured is totally up to you, you can simply use a .htcaccess file for basic auth or link to a PHP script which is evaluating the request or header parameters and then serves the ZIP file e.g.!

##More examples
Using single mapping file ...
``` json
  {
      "name": "XML-Sitemap for OXID",
      "vendor": "proudcommerce",
      "type": "oxid",
      "license": "GNU",
      "desc": {
        "en": "Generated an XML sitemap for OXID eshop.",
        "de": "Erzeugt eine XML-Sitemap für den Shop."
      },
      "tags": [
          "frontend",
          "seo",
          "sitemap"
      ],
      "versions": {
          "1.0.0": {
              "project": "https://github.com/proudcommerce/google_sitemap",
              "url": "https://github.com/proudcommerce/google_sitemap/archive/master.zip",
              "supported": [
                  	"4.9",
                  	"4.8",
                  	"4.7",
                  	"4.6"
              ],
              "mapping": [
              	{
                  	"src": "google_sitemap_xml.php",
                  	"dest": "google_sitemap_xml.php"
              	}
              ]
          }
      }
  }
```


Using more module versions ...
``` json
  {
      "name": "Mobile Theme",
      "vendor": "oxid",
      "type": "oxid",
      "license": "GNU",
      "desc": {
        "en": "Mobile theme for OXID eshop.",
        "de": "Mobile Theme für den OXID eShop."
      },
      "tags": [
          "frontend",
          "mobile",
          "theme"
      ],
      "versions": {
          "1.3.0": {
              "project": "https://github.com/OXID-eSales/mobile_theme/tree/b-1.3",
              "url": "https://github.com/OXID-eSales/mobile_theme/archive/v1.3.0.zip",
              "supported": [
                  	"4.9",
                  	"4.8"
              ],
              "mapping": [
              	{
                  	"src": "source/modules/oe/",
                  	"dest": "modules/oe/"
                }
              ]
          },
          "1.1.0": {
              "project": "https://github.com/OXID-eSales/mobile_theme/tree/b-1.1",
              "url": "https://github.com/OXID-eSales/mobile_theme/archive/v1.1.0.zip",
              "supported": [
                  	"4.7"
              ],
              "mapping": [
              	{
                  	"src": "source/modules/oe/",
                  	"dest": "modules/oe/"
              	}
              ]
          }
      }
  }
```


Using more module directory / file mappings ...
``` json
  {
      "name": "TOXID cURL",
      "vendor": "marmalade",
      "type": "oxid",
      "license": "unknown",
      "desc": {
        "en": "TOXID cURL enables you to load dynamic CMS content into your OXID eShop.",
        "de": "TOXID cURL bietet die Möglichkeit dynamischen CMS Content in den OXID eShop einzubinden"
      },
      "tags": [
      	"frontend",
          "content",
          "wordpress",
          "typo3",
          "redaxo"
      ],
      "versions": {
          "2.0.0": {
              "project": "https://github.com/jkrug/TOXID-cURL",
              "url": "https://github.com/jkrug/TOXID-cURL/archive/master.zip",
              "supported": [
              		"4.9",
                  	"4.8",
                  	"4.7"
              ],
              "mapping": [
              	{
                  	"src": "",
                  	"dest": "modules/toxid_curl/"
              	},
              	{
                  	"src": "smarty/plugins/",
                  	"dest": "smarty/plugins/"
              	}
              ]
          }
      }
  }
```


Using hooks ...
``` json
{
    "name": "oxid|JSON",
    "vendor": "shoptimax",
    "type": "oxid",
    "license": "GNU",
    "desc": {
      "en": "REST interface for the OXID eShop using the Tonic PHP framework with AngularJS backend.",
      "de": "REST Interface für den OXID eShop."
    },
    "tags": [
        "backend",
        "REST",
        "Tonic",
        "angularjs"
    ],
    "versions": {
        "1.0.0": {
            "project": "https://github.com/shoptimax/oxidjson",
            "url": "https://github.com/shoptimax/oxidjson/archive/master.zip",
            "supported": [
                "4.8",
                "4.7"
            ],
            "mapping": [
                {
                    "src": "app/",
                    "dest": "app/"
                },
                {
                    "src": "modules/",
                    "dest": "modules/"
                },
                {
                    "src": "oxrest/",
                    "dest": "oxrest/"
                }
            ]
        }
    },
    "hooks": {
        "preinstall": {
            "type" : "alert",
            "message": "Thank you for using oxid|json! Have fun with this module :)"
        },
        "postinstall": {
            "type" : "overlay",
            "message": "Please adjust your .htaccess file and make sure that the required libs are installed!",
            "link": "https://github.com/shoptimax/oxidjson"
        }
    }
}
```