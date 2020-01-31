# HiLink API

## Table of Contents 

1. [General instructions](https://github.com/pearlxcore/Huawei-Router-Tool/wiki#1-general-instructions)
2. API pages - Requests and Responses 

   * Cradle module
   * DDNS module
   * Device module
   * DHCP module
   * Diagnosis module
   * Dialup module
   * Filemanager module
   * Global module
   * Host module
   * Language module
   * Monitoring module
   * Net module
   * Online-update module
   * OTA module
   * Pb module
   * PIN module
   * Redirection module
   * Sdcard module
   * Security module
   * SMS module
   * Sntp module
   * STK module
   * The user module
   * USSD module
   * Voice module
   * Webserver module
   * WLAN module
   * Comments 

3. API usage 
4. Error numbers
5. Other
    * Modification of WebUI files on the example of unlocking Polish in a configuration file
    * Automatic PIN administration - modification of the autorun.sh script
    * List of configuration pages on the HiLink device
    * List of JavaScript files 
6. Sources of Knowledge 

***

## 1. General instructions 

The HiLink API can be divided into two variants:

1. Information option:
    This variant usually requires downloading ( GET ) the appropriate page from the modem ( http://hi.link or http://192.168.8.1 ). That is, getting a response right away.
2. Control / configuration variant:
    It requires sending ( POST ) the request with the address of the appropriate page to the modem. In response to a successful response, we usually receive - OK . 

The information variant and control variant usually have the same addresses.

Some versions of the software may require a valid token to verify the session (I did not find any information when the token changes, the token can be disabled by editing configuration files)

As far as I was able to determine this HiLink software is unified. This means that, for example, the HiLink modem contains the same WebUI files as the HiLink router and vice versa. Of course, this does not mean that we turn on, for example, WiFi. Some API pages are blocked by hardware or configuration files.

The following list of API addresses is based on JavaScript files contained in the modified WebUI for the E3372s-153 modem. From the same files are specified requests and responses. The answers below are supplemented in a few cases based on the responses of the E3372s-153 modem.

The list has been sorted alphabetically by module name to which the API data refers.

## 2. API pages - Requests and Responses 

### Cradle module 

**Getting basic information about cradle (?)**

* url: [http://192.168.8.1/api/cradle/basic-info](http://192.168.8.1/api/cradle/basic-info)
* method: GET
* request: none
* reply:

```xml
<response>
<connectionmode></connectionmode>
<pppoeuser></pppoeuser>
<pppoepwd></pppoepwd>
<dialmode></dialmode>
<maxidletime></maxidletime>
<pppoemtu></pppoemtu>
<dynamicipmtu></dynamicipmtu>
<ipaddress></ipaddress>
<netmask></netmask>
<gateway></gateway>
<primarydns></primarydns>
<secondarydns></secondarydns>
<staticipmtu></staticipmtu>
<dynamicsetdnsmanual></dynamicsetdnsmanual>
<dynamicprimarydns></dynamicprimarydns>
<dynamicsecondarydns></dynamicsecondarydns>
</response>
```

* Comments:
  * pppoeuser , pppoepwd cannot contain some characters, so you must replace them by the formula:

    * ' & ' - ' & amp; '
    * " ' " -' & apos; '
    * ' " ' - ' & quot; '
    * ' < ' - ' & lt; '
    * ' > ' - ' & gt; '

  * connectionmode:

    * 0 - automatic
    * 1 - PPPoE + Dynamic IP address
    * 2 - PPPoE
    * 3 - Dynamic IP address
    * 4 - Static IP address
    * 5 - LAN only 

  * dialmode:

    * 0 - automatic
    * 1 - On request

**Cradle network settings (?)**

* url: [http://192.168.8.1/api/cradle/basic-info](http://192.168.8.1/api/cradle/basic-info)
* method: POST
* request:

```xml
    <request>
    <connectionmode></connectionmode>
    <pppoeuser></pppoeuser>
    <pppoepwd></pppoepwd>
    <dialmode></dialmode>
    <maxidletime></maxidletime>
    <pppoemtu></pppoemtu>
    <dynamicipmtu></dynamicipmtu>
    <ipaddress></ipaddress>
    <netmask></netmask>
    <gateway></gateway>
    <primarydns></primarydns>
    <secondarydns></secondarydns>
    <staticipmtu></staticipmtu>
    <dynamicsetdnsmanual></dynamicsetdnsmanual>
    <dynamicprimarydns></dynamicprimarydns>
    <dynamicsecondarydns></dynamicsecondarydns>
    </request>
```
* reply:
```xml
    <response>OK</response>
```
* Comments:
  * pppoeuser , pppoepwd cannot contain some characters, so you must replace them by the formula:

    * ' & ' - ' & amp; '
    * " ' " -' & apos; '
    * ' " ' - ' & quot; ',
    * ' < ' - ' & lt; '
    * ' > ' - ' & gt; ' 

  * connectionmode:

    * 0 - automatic
    * 1 - PPPoE + Dynamic IP address
    * 2 - PPPoE
    * 3 - Dynamic IP address
    * 4 - Static IP address
    * 5 - LAN only 

  * dialmode:

    * 0 - automatic
    * 1 - On request 

**Set the device's MAC address**

* url: http://192.168.8.1/api/cradle/current-mac
* method: POST
* request:

```xml
    <request>
    <currentmac>00:00:00:00:00:00</currentmac>
    </request>
```
* reply:

```xml
    <response>OK</response>
```
* Notes: none 


**Get information about the factory MAC address of the device**

* url: http://192.168.8.1/api/cradle/factory-mac
* method: GET
* request: none
* reply:

```xml
    <response>
    <factorymac></factorymac>
    </response>
```

* Notes: none 

**Getting information about MAC addresses**

* url: http://192.168.8.1/api/cradle/mac-info
* method: GET
* request: none
* reply:

```xml
    <response>
    <currentmac></currentmac>
    <hostmac></hostmac>
    </response>
```

* Notes: none 

**Get cradle status information (?)**

* url: http://192.168.8.1/api/cradle/status-info
* method: GET
* request: none
* reply:

```xml
    <response>
    <cradlestatus></cradlestatus>
    <connectstatus></connectstatus>
    <connectionmode></connectionmode>
    <currenttime></currenttime>
    <ipaddress></ipaddress>
    <netmask></netmask>
    <gateway></gateway>
    <primarydns></primarydns>
    <secondarydns></secondarydns>
    </response>
```

* Comments:
  * connectstatus:
    * 900 - connecting
    * 901 - connected
    * 902 - disconnected
    * 903 - disconnection
    * 904 - connection error
    * 905 - no PPPoE account
    * 906 - incorrect PPPoE account 

  * connectionmode:

    * 0 - automatic
    * 1 - PPPoE + Dynamic IP address
    * 2 - PPPoE
    * 3 - Dynamic IP address
    * 4 - Static IP address
    * 5 - LAN only 

### DDNS module

**Download DNS list download**

* url: http://192.168.8.1/api/ddns/ddns-list
* method: GET
* request: none
* reply:

```xml
    <response>
    <ddnss>
    <ddns>
    <index></index>
    <provider></provider>
    <status></status>
    <domainname></domainname>
    <username></username>
    <password></password>
    </ddns>
    <ddns>
    ...
    </ddns>
    ...
    </ddnss>
    </response>
```

* Notes: none 

**DNS setup**

* url: http://192.168.8.1/api/ddns/ddns-list
* method: POST
* request:

```xml
    <request>
    <ddnss>
    <ddns>
    <index></index>
    <provider></provider>
    <status></status>
    <domainname></domainname>
    <username></username>
    <password></password>
    </ddns>
    <ddns>
    ...
    </ddns>
    ...
    </ddnss>
    </request>
```

* reply:

```xml
    <response>OK</response>
```
* Notes: none 
