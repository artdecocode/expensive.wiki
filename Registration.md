Domain registration from the command-line is made easy with [`expensive`](https://nameexpensive.com). Passing `-r` flag will result in acquiring the domain name. The default account address will be used for all WHOIS fields, such as `Registrant`, `Tech`, `Admin` and `AuxBilling`.

<table>
 <thead>
  <tr>
   <th>Argument</th> 
   <th>Short</th>
   <th>Description</th>
  </tr>
 </thead>
  <tr>
   <td>--promo</td>
   <td>-p</td>
   <td>Use this promo code on registration.</td>
  </tr>
  <tr>
   <td>--years</td>
   <td>-y</td>
   <td>The number of years that the domain should be registered for.</td>
  </tr>
</table>

<table>
<tr/>
<tr><td>

```sh
expensive example.co -r
```
</td></tr>
<tr><td>
  [[register.gif|alt=Registering a domain name.]]
  </td></tr>
</table>