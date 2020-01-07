_Expensive_ can set and unset DNS host records when using _Namecheap_ DNS service. This is ideal for dev-ops engineers native to CLI environment who want to avoid having to click through the web-interface.

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Arguments](#arguments)
- [Creating TXT Record](#creating-txt-record)
- [Deleting Records](#deleting-records)
- [Example](#example)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Arguments

This is the list of all possible arguments which can be used to manipulate DNS hosts.

<table>
 <thead>
  <tr>
   <th>Argument</th> 
   <th>Short</th>
   <th>Description</th>
  </tr>
 </thead>
  <tr>
   <td>--record</td>
   <td></td>
   <td>The record type. Can be one of the following:
    <code>A</code>, <code>AAAA</code>, <code>ALIAS</code>, <code>CAA</code>, <code>CNAME</code>, <code>MX</code>, <code>MXE</code>,
    <code>NS</code>, <code>TXT</code>, <code>URL</code>, <code>URL301</code>, <code>FRAME</code>.</td>
  </tr>
  <tr>
   <td>--TXT</td>
   <td>-TXT</td>
   <td>Add a TXT record with this address to the domain.
    Alias for <code>--record TXT --address <TXT></code>.</td>
  </tr>
  <tr>
   <td>--A</td>
   <td>-A</td>
   <td>Add an <code>A</code> record with this address to the domain.
    Alias for <code>--record A --address <A></code>.</td>
  </tr>
  <tr>
   <td>--CNAME</td>
   <td>-CNAME</td>
   <td>Add a CNAME record with this address to the domain.
    <code>--record CNAME --address <CNAME></code>.</td>
  </tr>
  <tr>
   <td>--ttl</td>
   <td></td>
   <td>When adding host records, sets the <em>TTL</em>.
    By default, namecheap sets 1800.</td>
  </tr>
  <tr>
   <td>--host</td>
   <td></td>
   <td>The host name for adding dns records. Default <code>@</code>.</td>
  </tr>
  <tr>
   <td>--address</td>
   <td></td>
   <td>The address of the new host record.</td>
  </tr>
  <tr>
   <td>--mxpref</td>
   <td></td>
   <td>MX preference for hosts. Applicable to MX records only.</td>
  </tr>
  <tr>
   <td>--github</td>
   <td>-g</td>
   <td>Setup GitHub pages for the apex domain as per docs
    https://git.io/fjyr7 Also removes the parking page
    and URL redirect. All other hosts are kept itact.</td>
  </tr>
  <tr>
   <td>--delete</td>
   <td>-d</td>
   <td>Remove the specified host record.</td>
  </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## Creating TXT Record

To create a TXT record, there's the `TXT` alias, which set the type _TXT_ and address equal to the value of the passed argument.

```sh
expensive expensive-demo.com --TXT github-wiki
```

<pre>Getting current hosts<a id="_ind2" href="#_ind2"><img src=".documentary/indicatrix.gif"></a>
Setting 4 host records<a id="_ind2" href="#_ind2"><img src=".documentary/indicatrix.gif"></a>
Successfully set { RecordType: 'TXT',
  Address: 'github-wiki',
  HostName: '@' } on expensive-demo.com.
Fetching updated hosts<a id="_ind2" href="#_ind2"><img src=".documentary/indicatrix.gif"></a>

Name  Type                  Address                 TTL 
www   CNAME  parkingpage.namecheap.com.             1800
@     TXT    google-site-verification=YtZVj7zCv0Xf
4rPmon2wB0bxWXshKmgKq8dL8WgRXV4  1800
@     TXT    github-wiki                            1800
@     URL    http://www.expensive-demo.com?from=@   1800</pre>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>


## Deleting Records

To delete a record, the `--delete` flag should be set. All other arguments must be set to match the record being deleted. If, for example, only the `--record A` is passed without the `--address`, _Expensive_ will remove all host records of type _A_.

```sh
wiki~:$ expensive expensive-demo.com --TXT github-wiki --delete
```

<pre>Getting current hosts<a id="_ind3" href="#_ind3"><img src=".documentary/indicatrix.gif"></a>
Are you sure you want to unset { RecordType: 'TXT',
  Address: 'github-wiki',
  HostName: '@' } (y/n): [y] y
Setting 3 host records<a id="_ind3" href="#_ind3"><img src=".documentary/indicatrix.gif"></a>
Successfully deleted { RecordType: 'TXT',
  Address: 'github-wiki',
  HostName: '@' } on expensive-demo.com.
Fetching updated hosts<a id="_ind3" href="#_ind3"><img src=".documentary/indicatrix.gif"></a>

Name  Type                  Address                 TTL 
www   CNAME  parkingpage.namecheap.com.             1800
@     TXT    google-site-verification=YtZVj7zCv0Xf
4rPmon2wB0bxWXshKmgKq8dL8WgRXV4  1800
@     URL    http://www.expensive-demo.com?from=@   1800</pre>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## Example

_The example shows how to set the `AAAA` record with a given TTL for the `www` subdomain (host):_

```console
wiki:~$ expensive expensive-demo.com --record AAAA --address 10.10.10.10 --ttl 3600 --host www
```

<pre>Getting current hosts<a id="_ind4" href="#_ind4"><img src=".documentary/indicatrix.gif"></a>
Setting 4 host records<a id="_ind4" href="#_ind4"><img src=".documentary/indicatrix.gif"></a>
Successfully set { RecordType: 'AAAA',
  Address: '10.10.10.10',
  HostName: 'www',
  TTL: '3600' } on expensive-demo.com.
Fetching updated hosts<a id="_ind4" href="#_ind4"><img src=".documentary/indicatrix.gif"></a>

Name  Type                  Address                 TTL 
www   AAAA   10.10.10.10                            3600
www   CNAME  parkingpage.namecheap.com.             1800
@     TXT    google-site-verification=YtZVj7zCv0Xf
4rPmon2wB0bxWXshKmgKq8dL8WgRXV4  1800
@     URL    http://www.expensive-demo.com?from=@   1800</pre>

_Unsetting the record is performed in the same way, but by adding the `-d` option:_

```console
wiki:~$ expensive expensive-demo.com --record AAAA --address 10.10.10.10 --ttl 3600 -d
```

<pre>Getting current hosts<a id="_ind5" href="#_ind5"><img src=".documentary/indicatrix.gif"></a>
Are you sure you want to unset { RecordType: 'AAAA',
  Address: '10.10.10.10',
  HostName: 'www',
  TTL: '3600' } (y/n): [y] y
Setting 3 host records<a id="_ind5" href="#_ind5"><img src=".documentary/indicatrix.gif"></a>
Successfully deleted { RecordType: 'AAAA',
  Address: '10.10.10.10',
  HostName: 'www',
  TTL: '3600' } on expensive-demo.com.
Fetching updated hosts<a id="_ind5" href="#_ind5"><img src=".documentary/indicatrix.gif"></a>

Name  Type                  Address                 TTL 
www   CNAME  parkingpage.namecheap.com.             1800
@     TXT    google-site-verification=YtZVj7zCv0Xf
4rPmon2wB0bxWXshKmgKq8dL8WgRXV4  1800
@     URL    http://www.expensive-demo.com?from=@   1800</pre>