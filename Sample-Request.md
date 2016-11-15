# Sample Request
## List Request
### GET http://(VAR_IP_PORT)/WebService/ServiceV3.asmx?WSDL
#### Request
##### Header
    Content-Type: application/x-www-form-urlencoded

## SOPA Request
### POST http://(VAR_IP_PORT)/WebService/ServiceV3.asmx
(VAR_ACTION) = "LoginListening"
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/(VAR_ACTION)
##### Content
    <?xml version=""1.0"" encoding=""utf-8""?>
    <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
      <soap:Header>
        <CredentialSoapHeader xmlns="http://www.open.com.cn">
          <Username>(VAR_ENCODED_USERNAME)</Username>
          <Password>(VAR_ENCODED_PASSWORD)</Password>
          <ClientCredential>
          83BCC79913F2331685F4851C4ED2DA72 E37438347941F22F6A873D18CE562AC9
          </ClientCredential>
        </CredentialSoapHeader>
      </soap:Header>
    <soap:Body>
      <(VAR_ACTION) xmlns="http://www.open.com.cn">
        ...
      </(VAR_ACTION)>
    </soap:Body>
    </soap:Envelope>
