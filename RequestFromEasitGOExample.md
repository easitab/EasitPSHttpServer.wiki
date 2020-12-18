# XML example of http request sent to EasitPSHttpServer

Below you can see how an item in Easit GO transfers to XML and to EasitPSHttpServer. Each property in the xml will be converted to a property for a PSObject that you can then access in your scripts. For example, you can access *managerFirstname* in your scripts with the variable *$easitObjects.managerFirstname*.

## Export configuration

<table cellpadding="1" cellspacing="1">
    <tr>
        <td style="text-align:center">ENG</td>
        <td style="text-align:center">SWE</td>
    </tr>
    <tr>
        <td style="text-align:center"><img alt="itemPropertyMapping-eng" src="img/itemPropertyMapping-eng.png" /></td>
		<td style="text-align:center"><img alt="itemPropertyMapping-swe" src="img/itemPropertyMapping-eng.png" /></td>
    </tr>
    <tr>
        <td style="text-align:center"></td>
        <td style="text-align:center"></td>
    </tr>
</table>

## XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<EasitImport type="" version="1.0">
   <Items>
      <Item uid="129"> <!-- unique identifier, not always same as items id -->
         <Properties>
            <Property name="firstname">Förnamn</Property>
            <Property name="mail">Epost</Property>
            <Property name="managerFirstname">ChefFörnamn</Property>
            <Property name="managerOrgName">Stockholm</Property>
            <Property name="managerId">2</Property>
            <Property name="title">Tekniker</Property>
            <Property name="building">2</Property>
            <Property name="room">3</Property>
            <Property name="lastname">Efternamn</Property>
            <Property name="managerUsername">here</Property>
            <Property name="managerFQDN">CN=Henrik Resare,OU=department,OU=users,OU=company,DC=webinar,DC=internal</Property>
            <Property name="phone">Telefon</Property>
            <Property name="id">129</Property>
            <Property name="position">Befattning</Property>
            <Property name="managerLastname">ChefEfternamn</Property>
            <Property name="username"/>
            <Property name="managerOrgId">7</Property>
         </Properties>
         <Attachments/>
      </Item>
   </Items>
   <ClientInfo>
      <ClientName>Easit BPE</ClientName>
      <ClientProperties>
         <ClientProperty name="identifier">addADUser</ClientProperty>
         <ClientProperty name="initializedByXmlExport">MCwCFHCHTgEM/ziovSDCk94GTaU9Nm1XAhRoRcAj5sJPeVX3Smcmptrv6aYIhg==</ClientProperty>
      </ClientProperties>
   </ClientInfo>
</EasitImport>
```