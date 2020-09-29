# Context
In the example below we have specified the itemIdentifier directly on the request.<br>
The event handler that uses the function Export item had the following settiings:<br>
* URL = http://localhost:9080/testfromeasit
* Identifier = null
* Configuration = To PSHttpServer

## Test request details:
* subject = Textbox
* description = Textbox (Large)
* contact = Item search
* id = Intbox
* status = Combobox
* identifier = Combobox
* category = MultiLevelCombobox

## Example 1:
Level for data source = Lowest (Selected value)

```<?xml version="1.0" encoding="UTF-8"?>
<EasitImport type="" version="1.0">
   <Items>
      <Item uid="1">
         <Properties>
            <Property name="subject">test</Property>
            <Property name="contact">firstname lastname</Property>
            <Property name="description">test</Property>
            <Property name="id">1</Property>
            <Property name="itemIdentifier">nameOfScript</Property>
            <Property name="category">Category2</Property>
            <Property name="status">Waiting Customer</Property>
         </Properties>
         <Attachments/>
      </Item>
   </Items>
   <ClientInfo>
      <ClientName>Easit BPE</ClientName>
      <ClientProperties>
         <ClientProperty name="identifier">null</ClientProperty>
         <ClientProperty name="initializedByXmlExport">MCwCFHNcPkffg/Elwb8ZeIuQ/IeNwgB6AhQUy2AizQfpVxHVWnIkaXpqO079GQ==</ClientProperty>
      </ClientProperties>
   </ClientInfo>
</EasitImport>
```

## Example 2:
Level for data source = Highest (Root value)

```<?xml version="1.0" encoding="UTF-8"?>
<EasitImport type="" version="1.0">
   <Items>
      <Item uid="1">
         <Properties>
            <Property name="subject">test</Property>
            <Property name="contact">firstname lastname</Property>
            <Property name="description">test</Property>
            <Property name="id">1</Property>
            <Property name="itemIdentifier">nameOfScript</Property>
            <Property name="category">Category1</Property>
            <Property name="status">Registered</Property>
         </Properties>
         <Attachments/>
      </Item>
   </Items>
   <ClientInfo>
      <ClientName>Easit BPE</ClientName>
      <ClientProperties>
         <ClientProperty name="identifier">null</ClientProperty>
         <ClientProperty name="initializedByXmlExport">MCwCFHNcPkffg/Elwb8ZeIuQ/IeNwgB6AhQUy2AizQfpVxHVWnIkaXpqO079GQ==</ClientProperty>
      </ClientProperties>
   </ClientInfo>
</EasitImport>
```

## Example 3:
Level for data source = All combined (Full path)

```<?xml version="1.0" encoding="UTF-8"?>
<EasitImport type="" version="1.0">
   <Items>
      <Item uid="1">
         <Properties>
            <Property name="subject">test</Property>
            <Property name="contact">firstname lastname</Property>
            <Property name="description">test</Property>
            <Property name="id">1</Property>
            <Property name="itemIdentifier">nameOfScript</Property>
            <Property name="category">Category1 / Category2</Property>
            <Property name="status">Open</Property>
         </Properties>
         <Attachments/>
      </Item>
   </Items>
   <ClientInfo>
      <ClientName>Easit BPE</ClientName>
      <ClientProperties>
         <ClientProperty name="identifier">null</ClientProperty>
         <ClientProperty name="initializedByXmlExport">MCwCFHNcPkffg/Elwb8ZeIuQ/IeNwgB6AhQUy2AizQfpVxHVWnIkaXpqO079GQ==</ClientProperty>
      </ClientProperties>
   </ClientInfo>
</EasitImport>
```

## Example 4:
Level for data source = All separated (Expanded columns)

```<?xml version="1.0" encoding="UTF-8"?>
<EasitImport type="" version="1.0">
   <Items>
      <Item uid="1">
         <Properties>
            <Property name="category_3"/>
            <Property name="subject">test</Property>
            <Property name="category_2">Category2</Property>
            <Property name="contact">firstname lastname</Property>
            <Property name="category_1">Category1</Property>
            <Property name="description">test</Property>
            <Property name="id">1</Property>
            <Property name="itemIdentifier">nameOfScript</Property>
            <Property name="status">Waiting Customer</Property>
         </Properties>
         <Attachments/>
      </Item>
   </Items>
   <ClientInfo>
      <ClientName>Easit BPE</ClientName>
      <ClientProperties>
         <ClientProperty name="identifier">null</ClientProperty>
         <ClientProperty name="initializedByXmlExport">MCwCFHNcPkffg/Elwb8ZeIuQ/IeNwgB6AhQUy2AizQfpVxHVWnIkaXpqO079GQ==</ClientProperty>
      </ClientProperties>
   </ClientInfo>
</EasitImport>
```

## Example 5:
Level for data source = All separated (Expanded columns)
Use raw values = True

```
<?xml version="1.0" encoding="UTF-8"?>
<EasitImport type="" version="1.0">
   <Items>
      <Item uid="1">
         <Properties>
            <Property name="category_3">null:1</Property>
            <Property name="subject">test</Property>
            <Property name="category_2">709:1</Property>
            <Property name="contact">3:2</Property>
            <Property name="category_1">708:1</Property>
            <Property name="description">test</Property>
            <Property name="id">1</Property>
            <Property name="itemIdentifier">132:1</Property>
            <Property name="status">132:1</Property>
         </Properties>
         <Attachments/>
      </Item>
   </Items>
   <ClientInfo>
      <ClientName>Easit BPE</ClientName>
      <ClientProperties>
         <ClientProperty name="identifier">null</ClientProperty>
         <ClientProperty name="initializedByXmlExport">MCwCFHNcPkffg/Elwb8ZeIuQ/IeNwgB6AhQUy2AizQfpVxHVWnIkaXpqO079GQ==</ClientProperty>
      </ClientProperties>
   </ClientInfo>
</EasitImport>
```