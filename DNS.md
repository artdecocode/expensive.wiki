_Expensive_ can set and unset DNS host records when using _Namecheap_ DNS service. This is ideal for dev-ops engineers native to CLI environment who want to avoid having to click through the web-interface.

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Arguments](#arguments)
- [Creating TXT Record](#creating-txt-record)
- [Deleting Records](#deleting-records)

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
   <td></td>
   <td>Add a TXT record with this address to the domain.
    Alias for <code>--type TXT --address <TXT></code>.</td>
  </tr>
  <tr>
   <td>--CNAME</td>
   <td></td>
   <td>Add a CNAME record with this address to the domain.
    <code>--type CNAME --address <CNAME></code>.</td>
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
   <td></td>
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

```js
Successfully set { RecordType: 'TXT',
  Address: 'github-wiki',
  HostName: '@' } on expensive-demo.com. New hosts:

Name  Type   Address                                                             
www   CNAME  parkingpage.namecheap.com.                                          
@     TXT    google-site-verification=YtZVj7zCv0Xf4rPmon2wB0bxWXshKmgKq8dL8WgRXV4
@     URL    http://www.expensive-demo.com?from=@                                
@     TXT    github-wiki
```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>


## Deleting Records

To delete a record, the `--delete` flag should be set. All other arguments must be set to match the record being deleted. If, for example, only the `--record A` is passed without the `--address`, _Expensive_ will remove all host records of type _A_.

```sh
expensive expensive-demo.com --TXT github-wiki --delete
```

```js
Are you sure you want to unset { RecordType: 'TXT',
  Address: 'github-wiki',
  HostName: '@' } (y/n): [y] y
Successfully deleted { RecordType: 'TXT',
  Address: 'github-wiki',
  HostName: '@' } on expensive-demo.com. New hosts:

Name  Type   Address                                                             
www   CNAME  parkingpage.namecheap.com.                                          
@     TXT    google-site-verification=YtZVj7zCv0Xf4rPmon2wB0bxWXshKmgKq8dL8WgRXV4
@     URL    http://www.expensive-demo.com?from=@
```
