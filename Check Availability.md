To start a domain check in multiple zones, enter a word without a domain. Multiple words can be entered as well to check all of them. Maximum of 50 domains per request is allowed.

```sh
expensive domain[ domain2 ...domainN] [-f] [-z com,co,etc]
```

<table>
 <thead>
  <tr>
   <th>Argument</th> 
   <th>Short</th>
   <th>Description</th>
  </tr>
 </thead>
  <tr>
   <td>--free</td>
   <td>-f</td>
   <td>Display only free domains.</td>
  </tr>
  <tr>
   <td>--zones</td>
   <td>-z</td>
   <td>Check in these zones only.</td>
  </tr>
</table>

<table>
<tr/>
<tr><td>
  Checks the domain name in default 10 zones.

```sh
expensive testt
```
</td></tr>
<tr><td>
  [[check.gif|alt=Checking domains in multiple zones.]]
</td></tr>
<tr><td>
  Expensive can look up any number of domains that are passed in the command.

```sh
expensive latest detest cutest attest retest -f -z com,co,cc,io,app
```
</td></tr>
<tr><td>
  [[check-f.gif|alt=Checking free domains in specified zones.]]
</td></tr>

<tr><td>

To check a single domain, pass the domain name, e.g.,

```sh
expensive testt.co
```
</td></tr>
<tr><td>
  [[single.gif|alt=Checking a single domain.]]
</td></tr>
</table>