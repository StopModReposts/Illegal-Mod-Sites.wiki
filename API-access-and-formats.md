# Serialized Formats

StopModReposts provides its site list in various data formats that may be useful for developers. These list formats are available by querying an external API. We ask API users to be mindful about their request volume and to cache the site list. Please do not request the list more than once every 12 hours if possible. You may embed the list in your application if you find this to be a feasible approach. An identifying user-agent (preferrably with some kind of contact information included) is required for all API requests.

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">The StopModReposts list</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://stopmodreposts.org/" property="cc:attributionName" rel="cc:attributionURL">StopModReposts</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.<br />Based on a work at <a xmlns:dct="http://purl.org/dc/terms/" href="http://git.io/jaBI" rel="dct:source">http://git.io/jaBI</a>.

&nbsp;

> ℹ By using the API you agree to send annonymous usage data to our third party provider(s). More info below.

&nbsp;
&nbsp;

## General usage
1. To request the format of a specific game list, add the list's name between the request domain and path.
E.g. All lists: https://api.stopmodreposts.org/sites.json, Minecraft only: https://api.stopmodreposts.org/minecraft/sites.json (because of minecraft.yaml).
2. Empty site attributes are filled with "/". E.g. `"path": "/"`.

&nbsp;
&nbsp;
***
&nbsp;
&nbsp;

## JavaScript Object Notation (JSON)

### Request

https://api.stopmodreposts.org/sites.json

### Response

```json
[
    {
        "domain": "example.com",
        "notes": "Malware alert!",
        "path": "/",
        "reason": "Illegal redistribution"
    },
    ...
]
```

## Extensible Markup Language (XML)

### Request

https://api.stopmodreposts.org/sites.xml

### Response

```xml
<sites>
    <site>
        <domain>example.com</domain>
        <notes>Malware alert!</notes>
        <path>/</path>
        <reason>Illegal redistribution</reason>
    </site>
    ...
</sites>
```

## YAML Ain't Markup Language (YAML)

### Request

https://api.stopmodreposts.org/sites.yaml

### Response

```yaml
- domain: example.com
  notes: Malware alert!
  path: /
  reason: Illegal redistribution
  ...
```

## Plain text

### Request

https://api.stopmodreposts.org/sites.txt

### Response

```
example.com
example.net
example.org
...
```

## Hosts file (HOSTS.TXT)

### Request

https://api.stopmodreposts.org/hosts.txt

### Response

```
# Informational header at the top of the file

0.0.0.0	example.com
0.0.0.0	example.net
0.0.0.0	example.org
...
0.0.0.0	www.example.com
0.0.0.0	www.example.net
0.0.0.0	www.example.org
...

# === End of StopModReposts site list ===
```

## uBlacklist format

### Request

https://api.stopmodreposts.org/ublacklist.txt

### Response

```
*://*.example.com/*
*://*.example.net/*
*://*.example.org/*
```
