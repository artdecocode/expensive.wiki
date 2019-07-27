To request data from the WHOIS database from [`namecheap.com`](https://nameexpensive.com) website, the `--whois` or `-w` option can be used. Data will be printed in short form, with dates parsed to show the number of days passed since registration, and remaining until the domain is free.

```sh
expensive test.org -w
```

```fs
Domain Name: TEST.ORG
Registrar URL: http://www.psi-usa.info
Updated Date: 2019-7-27 04:31:37 (1 day ago)
Creation Date: 1997-7-27 08:00:00 (8036 days ago)
Registry Expiry Date: 2020-7-26 07:00:00 (in 364 days)
Name Server: NS0.TMT.DE
 NS4.TMT.DE
 NS3.TMT.DE
 NS2.TMT.DE
 NS1.TMT.DE
```

To request the extended form, the `--Whois` argument needs to be supplied.

<code>expensive test.org --Whois</code>

```fs
Domain Name: TEST.ORG
Registry Domain ID: D380528-LROR
Registrar WHOIS Server: whois.psi-usa.info
Registrar URL: http://www.psi-usa.info
Updated Date: 2019-07-27T01:31:37Z
Creation Date: 1997-07-27T04:00:00Z
Registry Expiry Date: 2020-07-26T04:00:00Z
Registrar Registration Expiration Date:
Registrar: PSI-USA, Inc. dba Domain Robot
Registrar IANA ID: 151
Registrar Abuse Contact Email: domain-abuse@psi-usa.info
Registrar Abuse Contact Phone: +49.94159559482
Reseller:
Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited
Domain Status: autoRenewPeriod https://icann.org/epp#autoRenewPeriod
Registrant Organization: TMT Teleservice GmbH &amp; Co.KG
Registrant State/Province: Bayern
Registrant Country: DE
Name Server: NS0.TMT.DE
Name Server: NS4.TMT.DE
Name Server: NS3.TMT.DE
Name Server: NS2.TMT.DE
Name Server: NS1.TMT.DE
DNSSEC: unsigned
URL of the ICANN Whois Inaccuracy Complaint Form https://www.icann.org/wicf/)
&gt;&gt;&gt; Last update of WHOIS database: 2019-07-27T20:28:06Z
```