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
### POST http://(VAR_IP_PORT)/WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/GetListeningProgress
##### Content

	<?xml version="1.0" encoding="utf-8"?
	<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
	<soap:Header>
		<CredentialSoapHeader xmlns="http://www.open.com.cn">
			<Username>(VAR_ENCODED_USERNAME)</Username>
			<Password>(VAR_ENCODED_PASSWORD)</Password>
			<ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
		</CredentialSoapHeader>
	</soap:Header>
	<soap:Body>
		<GetListeningProgress xmlns="http://www.open.com.cn">
			<UserID>9083</UserID>
			<LevelID>3</LevelID>
		</GetListeningProgress>
	</soap:Body>
	</soap:Envelope>

#### Response Example
	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<soap:Body>
		<GetListeningProgressResponse xmlns="http://www.open.com.cn">
			<GetListeningProgressResult>0</GetListeningProgressResult>
			<SectionID>321J</SectionID>
			<SubSectionID>0</SubSectionID>
			<UnitID>2</UnitID>
		</GetListeningProgressResponse>
	</soap:Body>
	</soap:Envelope>

##### Decoded
    There is no need to decode

#### Response Handle
##### GetListeningProgressResult
* 0 -> Unit not completed
* 1 -> Unit completed

## Step 3-2

(if the unit was completed,update the end of unit to the server)

*No real packages was captured,its a deduced version*

### POST http://(VAR_IP_PORT)/WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/SetListeningUnitLearnStaus
##### Content

	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
	<soap:Header>
		<CredentialSoapHeader xmlns="http://www.open.com.cn">
			<Username>(VAR_ENCODED_USERNAME)</Username>
			<Password>(VAR_ENCODED_PASSWORD)</Password>
			<ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
		</CredentialSoapHeader>
	</soap:Header>
	<soap:Body>
		<SetListeningUnitLearnStaus xmlns="http://www.open.com.cn">
			<UserID>(VAR_ENCODED_USER_ID)</UserID>
			<LevelID>(VAR_ENCODED_LEVEL_ID)</LevelID>
			<UnitID>(VAR_ENCODED_UNIT_ID)</UnitID>
			<Status>(VAR_ENCODED_STATUS_ID)</Status>
		</SetListeningUnitLearnStaus>
	</soap:Body>
	</soap:Envelope>

#### Send Handle
##### Status
* 0 -> Unit started
* 1 -> Unit completed

#### Response Example
	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<soap:Body>
		<SetListeningUnitLearnStausResponse xmlns="http://www.open.com.cn">
			<SetListeningUnitLearnStausResult>69CA112421D2A3A00642664099C2391A</SetListeningUnitLearnStausResult>
		</SetListeningUnitLearnStausResponse>
	</soap:Body>
	</soap:Envelope>

##### Decoded
	<Status: 1
	SetListeningUnitLearnStausResult: 1

#### Response Handle
##### SetListeningUnitLearnStausResult
* 1 -> Successfully completed
* anyElse -> failed

## Step 3-3
(fetch server time to start)


### POST http://(VAR_IP_PORT)/WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/GetServerTime
##### Content

	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
	<soap:Header>
		<CredentialSoapHeader xmlns="http://www.open.com.cn">
			<Username>(VAR_ENCODED_USERNAME)</Username>
			<Password>(VAR_ENCODED_PASSWORD)</Password>
			<ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
		</CredentialSoapHeader>
	</soap:Header>
	<soap:Body>
		<GetServerTime xmlns="http://www.open.com.cn"/>
	</soap:Body>
	</soap:Envelope>

#### Response Example
	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<soap:Body>
		<GetServerTimeResponse xmlns="http://www.open.com.cn">
			<GetServerTimeResult>2016-11-16 12:41:51</GetServerTimeResult>
		</GetServerTimeResponse>
	</soap:Body>
	</soap:Envelope>

##### Decoded
	There is no need to decode

#### Response Handle
	stores GetServerTimeResult for later use

## Step 4
(send end of subsection package)


### POST http://(VAR_IP_PORT)/WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/SetListeningResponseInformation
##### Content

	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
		<soap:Header>
			<CredentialSoapHeader xmlns="http://www.open.com.cn">
			<Username>(VAR_ENCODED_USERNAME)</Username>
			<Password>(VAR_ENCODED_PASSWORD)</Password>
				<ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
			</CredentialSoapHeader>
		</soap:Header>
		<soap:Body>
			<SetListeningResponseInformation xmlns="http://www.open.com.cn">
				<UserID>(VAR_ENCODED_USER_ID)</UserID>
				<UserNumber>(VAR_ENCODED_USER_NUMBER)</UserNumber>
				<SectionID>(VAR_ENCODED_SECTION_ID)</SectionID>
				<SubSectionID>(VAR_ENCODED_SUB_SECTION_ID)</SubSectionID>
				<Response/>
				<Score>(VAR_ENCODED_SCORE)</Score>
				<IsSaveResponse>(CONST_ENCODED_0)</IsSaveResponse>
				<IsCompleted>(CONST_ENCODED_1)</IsCompleted>
				<BeginTime>(VAR_ENCODED_BEGIN_TIME)</BeginTime>
			</SetListeningResponseInformation>
		</soap:Body>
	</soap:Envelope>

#### Response Example
	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<soap:Body>
		<SetListeningResponseInformationResponse xmlns="http://www.open.com.cn">
			<SetListeningResponseInformationResult>69CA112421D2A3A00642664099C2391A</SetListeningResponseInformationResult>
		</SetListeningResponseInformationResponse>
	</soap:Body>
	</soap:Envelope>

##### Decoded
	Send Part:
	UserID: ****
	UserNumber: BE4BC63F-C5BF-4434-94AC-CA0CF6B4E4C2
	SectionID: 3414
	SubSectionID: 0
	Score: 0
	IsSaveResponse: 0
	IsCompleted: 1
	BeginTime: 2016-11-17 13:06:26

	recv part:
	SetListeningResponseInformationResult: 1

#### Response Handle
##### SetListeningResponseInformationResult
* 1 -> Successfully completed
* anyElse -> failed

## Step 5
(send start of section package)


### POST http://(VAR_IP_PORT)/WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/SetListeningResponseInformation
##### Content

	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
	<soap:Header>
		<CredentialSoapHeader xmlns="http://www.open.com.cn">
			<Username>(VAR_ENCODED_USERNAME)</Username>
			<Password>(VAR_ENCODED_PASSWORD)</Password>
			<ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
		</CredentialSoapHeader>
	</soap:Header>
	<soap:Body>
		<SetListeningResponseInformation xmlns="http://www.open.com.cn">
				<UserID>(VAR_ENCODED_USER_ID)</UserID>
				<UserNumber>(VAR_ENCODED_USER_NUMBER)</UserNumber>
				<SectionID>(VAR_ENCODED_SECTION_ID)</SectionID>
				<SubSectionID>(VAR_ENCODED_SUB_SECTION_ID)</SubSectionID>
				<Response/>
				<Score>(VAR_ENCODED_SCORE)</Score>
				<IsSaveResponse>(CONST_ENCODED_0)</IsSaveResponse>
				<IsCompleted>(CONST_ENCODED_0)</IsCompleted>
				<BeginTime>(VAR_ENCODED_BEGIN_TIME)</BeginTime>
		</SetListeningResponseInformation>
	</soap:Body>
	</soap:Envelope>

#### Response Example
	<?xml version="1.0" encoding="utf-8"?>
	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<soap:Body>
		<SetListeningResponseInformationResponse xmlns="http://www.open.com.cn">
	<SetListeningResponseInformationResult>69CA112421D2A3A00642664099C2391A</SetListeningResponseInformationResult>
		</SetListeningResponseInformationResponse>
	</soap:Body>
	</soap:Envelope>

##### Decoded
	Send Part:
	UserID: ****
	UserNumber: BE4BC63F-C5BF-4434-94AC-CA0CF6B4E4C2
	SectionID: 3417
	SubSectionID: 0
	Score: 0
	IsSaveResponse: 0
	IsCompleted: 0
	BeginTime: 2016-11-17 13:16:34

	recv part:
	SetListeningResponseInformationResult: 1

#### Response Handle
##### SetListeningResponseInformationResult
* 1 -> Successfully completed
* anyElse -> failed










