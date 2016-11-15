# NEIE HTTP Communication
## Step 1 
### GET http://(VAR_IP_PORT)/WebService/ServiceV3.asmx?WSDL
#### Request
##### Header
    Content-Type: application/x-www-form-urlencoded

#### Response Handle
check if response is not empty and including "LoginListeningResponse"

## Step 2
### POST http://(VAR_IP_PORT)/WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/LoginListening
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
      <LoginListening xmlns="http://www.open.com.cn">
        <UserName>(VAR_ENCODED_USERNAME)</UserName>
        <Password>(VAR_ENCODED_PASSWORD)</Password>
        <Version>(VAR_ENCODED_VERSION)</Version>
        <LevelID>(VAR_ENCODED_LEVELID)</LevelID>
      </LoginListening>
    </soap:Body>
    </soap:Envelope>

#### Response Example
      <?xml version="1.0" encoding="utf-8" ?>
      <soap:Envelope>
        <soap:Body>
          <LoginListeningResponse>
            <LoginListeningResult>5F0D4951CF3758EC3A8253D94B9B7FBF</LoginListeningResult>
            <UserID>5F0F3AF5CB6C00AEDA44384AF91A842F</UserID>
            <UserNumber>6AAFAC3E94325B610707A4620EEB6E90 AD6F12D63D3B0706CF477A77FF13CEE7 441D66D9C28977A57D4CB59CE9BCABC7</UserNumber>
            <ReturnMessage>C79A95BC3291926D0908D0D903181077</ReturnMessage>
           </LoginListeningResponse>
        </soap:Body>
      </soap:Envelope>

Please note: "ReturnMessage" is encoded in charset as GBK.

##### Decoded
    {
      LoginListeningResult: 2,
      UserID: 6721,
      UserNumber: 398728BA-71AE-4905-936F-94690B5A1DD1,
      ReturnMessage: 已激活！
    }

#### Response Handle
##### LoginListeningResult
* 0 -> Need Activation
* 1 -> Login Failed
* 2 -> Login Successfully

## Step 3
TOGO