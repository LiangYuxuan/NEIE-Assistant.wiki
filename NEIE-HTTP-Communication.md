# NEIE HTTP Communication
## Step 1
Get list of APIs
### GET /WebService/ServiceV3.asmx?WSDL
#### Request
##### Header
    Content-Type: application/x-www-form-urlencoded

#### Response
##### Handle
Check if response is not empty and including "LoginListeningResponse"

## Step 2
Login
### POST /WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/LoginListening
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
        <LoginListening xmlns="http://www.open.com.cn">
          <UserName>(VAR_ENCODED_USERNAME)</UserName>
          <Password>(VAR_ENCODED_PASSWORD)</Password>
          <Version>(VAR_ENCODED_VERSION)</Version>
          <LevelID>(VAR_ENCODED_LEVEL_ID)</LevelID>
        </LoginListening>
      </soap:Body>
    </soap:Envelope>
##### Variables
    {
      VAR_ENCODED_USERNAME,
      VAR_ENCODED_PASSWORD,
      VAR_ENCODED_VERSION: encode("4.0"),
      VAR_ENCODED_LEVEL_ID: encode("1" OR "2" OR "3" OR "4")
    }
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
      <soap:Header>
        <CredentialSoapHeader xmlns="http://www.open.com.cn">
          <Username>9D6877699312C7FF56188470BB58AD8B</Username>
          <Password>9D6877699312C7FF56188470BB58AD8B</Password>
          <ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
        </CredentialSoapHeader>
      </soap:Header>
      <soap:Body>
        <LoginListening xmlns="http://www.open.com.cn">
          <UserName>9D6877699312C7FF56188470BB58AD8B</UserName>
          <Password>9D6877699312C7FF56188470BB58AD8B</Password>
          <Version>E177C63489380D5D8DB6FE7EAC7A2F66</Version>
          <LevelID>FCD1971D52362DCC00E0ECFA722B272A</LevelID>
        </LoginListening>
      </soap:Body>
    </soap:Envelope>
###### Decoded
    {
      Username: "20162180044",
      Password: "20162180044",
      Version: "4.0",
      LevelID: "3"
    }

#### Response
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
      <soap:Body>
        <LoginListeningResponse xmlns="http://www.open.com.cn">
          <LoginListeningResult>5F0D4951CF3758EC3A8253D94B9B7FBF</LoginListeningResult>
          <UserID>5DA60AF6FB37E94AA5BB333B9E853803</UserID>
          <UserNumber>23E87B1AA14A4DCBEBD8105E804502EE  C6B46A39DD4DE697289A4420DE045CBB  92D82E3BC0E19F2CE3F7EE452305EDDF</UserNumber>
          <ReturnMessage>C79A95BC3291926D0908D0D903181077</ReturnMessage>
        </LoginListeningResponse>
      </soap:Body>
    </soap:Envelope>

*"ReturnMessage" is encoded in GBK charset.*
###### Decoded
    {
      LoginListeningResult: "2",
      UserID: "9083",
      UserNumber: "05D62FBF-6139-4D1A-B52C-C306ABFB1F97",
      ReturnMessage: "已激活！"
    }
##### Handle
###### LoginListeningResult
* 0 -> need activation
* 1 -> login failed
* 2 -> login successfully
* else -> fail

###### UserID
Store decode(this) as VAR_USER_ID

###### UserNumber
Store decode(this) as VAR_USER_NUMBER

## Step 3
Get current status
### POST /WebService/ServiceV3.asmx
#### Request
##### Header
    Content-Type: text/xml; charset=utf-8
    SOAPAction: http://www.open.com.cn/GetListeningProgress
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
    		<GetListeningProgress xmlns="http://www.open.com.cn">
    			<UserID>(VAR_USER_ID)</UserID>
    			<LevelID>(VAR_LEVEL_ID)</LevelID>
    		</GetListeningProgress>
    	</soap:Body>
  	</soap:Envelope>
##### Variables
    {
      VAR_ENCODED_USERNAME,
      VAR_ENCODED_PASSWORD,
      VAR_USER_ID: VAR_USER_ID,
      VAR_LEVEL_ID
    }
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
      <soap:Header>
        <CredentialSoapHeader xmlns="http://www.open.com.cn">
          <Username>9D6877699312C7FF56188470BB58AD8B</Username>
          <Password>9D6877699312C7FF56188470BB58AD8B</Password>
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
###### Decoded
    {
      Username: "20162180044",
      Password: "20162180044",
      UserID: "9083",
      LevelID: "3"
    }

#### Response
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
      <soap:Body>
        <GetListeningProgressResponse xmlns="http://www.open.com.cn">
          <GetListeningProgressResult>0</GetListeningProgressResult>
          <SectionID>3618</SectionID>
          <SubSectionID>0</SubSectionID>
          <UnitID>6</UnitID>
        </GetListeningProgressResponse>
      </soap:Body>
    </soap:Envelope>
###### Decoded
    {
      GetListeningProgressResult: "0",
      SectionID: "3618",
      SubSectionID: "0",
      UnitID: "6"
    }
##### Handle
###### GetListeningProgressResult
* 0 -> Unit not completed
* 1 -> Unit completed

###### SectionID
Store this as VAR_SECTION_ID

###### SubSectionID
Store this as VAR_SUB_SECTION_ID

###### UnitID
Store this as VAR_UNIT_ID

## Step 3-2
Report section status *(only need to report when section finished)*
### POST /WebService/ServiceV3.asmx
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
##### Variables
    {
      VAR_ENCODED_USERNAME,
      VAR_ENCODED_PASSWORD,
      VAR_ENCODED_USER_ID: encode(VAR_USER_ID),
      VAR_ENCODED_LEVEL_ID,
      VAR_ENCODED_UNIT_ID: encode(VAR_UNIT_ID),
      VAR_ENCODED_STATUS_ID: (from Step 3 if unit completed ? 1 : 0)
    }
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
      <soap:Header>
        <CredentialSoapHeader xmlns="http://www.open.com.cn">
          <Username>9D6877699312C7FF56188470BB58AD8B</Username>
          <Password>9D6877699312C7FF56188470BB58AD8B</Password>
          <ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
        </CredentialSoapHeader>
      </soap:Header>
      <soap:Body>
        <SetListeningUnitLearnStaus xmlns="http://www.open.com.cn">
          <UserID>5DA60AF6FB37E94AA5BB333B9E853803</UserID>
          <LevelID>FCD1971D52362DCC00E0ECFA722B272A</LevelID>
          <UnitID>67E3E763019A2E89B7D64EEC2A86E5DA</UnitID>
          <Status>69CA112421D2A3A00642664099C2391A</Status>
        </SetListeningUnitLearnStaus>
      </soap:Body>
    </soap:Envelope>
###### Decoded
    {
      Username: "20162180044",
      Password: "20162180044",
      UserID: "9083",
      LevelID: "3",
      UnitID: "6",
      Status: "1"
    }

#### Response
##### Example
  	<?xml version="1.0" encoding="utf-8"?>
  	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  	<soap:Body>
  		<SetListeningUnitLearnStausResponse xmlns="http://www.open.com.cn">
  			<SetListeningUnitLearnStausResult>69CA112421D2A3A00642664099C2391A</SetListeningUnitLearnStausResult>
  		</SetListeningUnitLearnStausResponse>
  	</soap:Body>
  	</soap:Envelope>
###### Decoded
    {
      SetListeningUnitLearnStausResult: 1
    }
##### Handle
###### SetListeningUnitLearnStausResult
* 1 -> success
* else -> fail

## Step 3-3
Get server time
### POST /WebService/ServiceV3.asmx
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
  		<GetServerTime xmlns="http://www.open.com.cn"/></GetServerTime>
  	</soap:Body>
  	</soap:Envelope>
##### Variables
    {
      VAR_ENCODED_USERNAME,
      VAR_ENCODED_PASSWORD
    }
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
    <soap:Header>
      <CredentialSoapHeader xmlns="http://www.open.com.cn">
        <Username>9D6877699312C7FF56188470BB58AD8B</Username>
        <Password>9D6877699312C7FF56188470BB58AD8B</Password>
        <ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
      </CredentialSoapHeader>
    </soap:Header>
    <soap:Body>
      <GetServerTime xmlns="http://www.open.com.cn"/></GetServerTime>
    </soap:Body>
    </soap:Envelope>
###### Decoded
    {
      Username: "20162180044",
      Password: "20162180044"
    }

#### Response
##### Example
  	<?xml version="1.0" encoding="utf-8"?>
  	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    	<soap:Body>
    		<GetServerTimeResponse xmlns="http://www.open.com.cn">
    			<GetServerTimeResult>2016-11-16 12:41:51</GetServerTimeResult>
    		</GetServerTimeResponse>
    	</soap:Body>
  	</soap:Envelope>
###### Decoded
    {
      GetServerTimeResult: "2016-11-16 12:41:51"
    }
##### Handle
###### GetServerTimeResult
Store this as VAR_BEGIN_TIME

## Step 4
Repost end of section
### POST /WebService/ServiceV3.asmx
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
  				<IsSaveResponse>(VAR_ENCODED_IS_SAVE_RESPONSE)</IsSaveResponse>
  				<IsCompleted>(VAR_ENCODED_IS_COMPLETED)</IsCompleted>
  				<BeginTime>(VAR_ENCODED_BEGIN_TIME)</BeginTime>
  			</SetListeningResponseInformation>
  		</soap:Body>
  	</soap:Envelope>
##### Variables
    {
      VAR_ENCODED_USERNAME,
      VAR_ENCODED_PASSWORD,
      VAR_ENCODED_USER_ID: encode(VAR_USER_ID),
      VAR_ENCODED_USER_NUMBER: encode(VAR_USER_NUMBER),
      VAR_ENCODED_SECTION_ID: encode(VAR_SECTION_ID),
      VAR_ENCODED_SUB_SECTION_ID: encode(VAR_SUB_SECTION_ID),
      VAR_ENCODED_SCORE: encode(0 OR random(VAR_SCORE_MIN, 100)),
      VAR_ENCODED_IS_SAVE_RESPONSE: encode("0"),
      VAR_ENCODED_IS_COMPLETED: encode("1"),
      VAR_ENCODED_BEGIN_TIME: encode(VAR_BEGIN_TIME)
    }
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
      <soap:Header>
        <CredentialSoapHeader xmlns="http://www.open.com.cn">
          <Username>9D6877699312C7FF56188470BB58AD8B</Username>
          <Password>9D6877699312C7FF56188470BB58AD8B</Password>
          <ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
        </CredentialSoapHeader>
      </soap:Header>
      <soap:Body>
        <SetListeningResponseInformation xmlns="http://www.open.com.cn">
          <UserID>5DA60AF6FB37E94AA5BB333B9E853803</UserID>
          <UserNumber>23E87B1AA14A4DCBEBD8105E804502EE  C6B46A39DD4DE697289A4420DE045CBB  92D82E3BC0E19F2CE3F7EE452305EDDF</UserNumber>
          <SectionID>43252577D99FD772DBEA9A60DD170C1D</SectionID>
          <SubSectionID>3E0D799AA4A827B6FBD83D2AC1C828BF</SubSectionID>
          <Response></Response>
          <Score>DD6B0EF4BC9FA2FE4AE051E71FF916C0</Score>
          <IsSaveResponse>3E0D799AA4A827B6FBD83D2AC1C828BF</IsSaveResponse>
          <IsCompleted>69CA112421D2A3A00642664099C2391A</IsCompleted>
          <BeginTime>292521C3B757787BCC86F43A2665BD99 754625A8E451373DBD42612960AC9A27</BeginTime>
        </SetListeningResponseInformation>
      </soap:Body>
    </soap:Envelope>
###### Decoded
    {
      Username: "20162180044",
      Password: "20162180044",
      UserID: "9083",
      UserNumber: "05D62FBF-6139-4D1A-B52C-C306ABFB1F97",
      SectionID: "3618",
      SubSectionID: "0",
      Score: "90.7",
      IsSaveResponse: "0",
      IsCompleted: "1",
      BeginTime: "2016-11-16 12:41:51"
    }

#### Response
##### Example
  	<?xml version="1.0" encoding="utf-8"?>
  	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    	<soap:Body>
    		<SetListeningResponseInformationResponse xmlns="http://www.open.com.cn">
    			<SetListeningResponseInformationResult>69CA112421D2A3A00642664099C2391A</SetListeningResponseInformationResult>
    		</SetListeningResponseInformationResponse>
    	</soap:Body>
  	</soap:Envelope>
###### Decoded
    {
      SetListeningResponseInformationResult: 1
    }
##### Handle
###### SetListeningResponseInformationResult
* 1 -> success
* else -> fail

## Step 5
Report start of section
### POST /WebService/ServiceV3.asmx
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
    				<Response></Response>
    				<Score>(VAR_ENCODED_SCORE)</Score>
    				<IsSaveResponse>(VAR_ENCODED_IS_SAVE_RESPONSE)</IsSaveResponse>
    				<IsCompleted>(VAR_ENCODED_IS_COMPLETED)</IsCompleted>
    				<BeginTime>(VAR_ENCODED_BEGIN_TIME)</BeginTime>
    		</SetListeningResponseInformation>
    	</soap:Body>
  	</soap:Envelope>
##### Variables
    Store 0 as VAR_SUB_SECTION_ID


    {
      VAR_ENCODED_USERNAME,
      VAR_ENCODED_PASSWORD,
      VAR_ENCODED_USER_ID: encode(VAR_USER_ID),
      VAR_ENCODED_USER_NUMBER: encode(VAR_USER_NUMBER),
      VAR_ENCODED_SECTION_ID: encode(VAR_SECTION_ID),
      VAR_ENCODED_SUB_SECTION_ID: encode(VAR_SUB_SECTION_ID),
      VAR_ENCODED_SCORE: encode("0"),
      VAR_ENCODED_IS_SAVE_RESPONSE: encode("0"),
      VAR_ENCODED_IS_COMPLETED: encode("0"),
      VAR_ENCODED_BEGIN_TIME: encode(VAR_BEGIN_TIME)
    }
##### Example
    <?xml version="1.0" encoding="utf-8"?>
    <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
      <soap:Header>
        <CredentialSoapHeader xmlns="http://www.open.com.cn">
          <Username>9D6877699312C7FF56188470BB58AD8B</Username>
          <Password>9D6877699312C7FF56188470BB58AD8B</Password>
          <ClientCredential>83BCC79913F2331685F4851C4ED2DA72  E37438347941F22F6A873D18CE562AC9</ClientCredential>
        </CredentialSoapHeader>
      </soap:Header>
      <soap:Body>
        <SetListeningResponseInformation xmlns="http://www.open.com.cn">
          <UserID>5DA60AF6FB37E94AA5BB333B9E853803</UserID>
          <UserNumber>23E87B1AA14A4DCBEBD8105E804502EE  C6B46A39DD4DE697289A4420DE045CBB  92D82E3BC0E19F2CE3F7EE452305EDDF</UserNumber>
          <SectionID>09EED205E49272FCBCC8C76D8FDFA998</SectionID>
          <SubSectionID>3E0D799AA4A827B6FBD83D2AC1C828BF</SubSectionID>
          <Response></Response>
          <Score>3E0D799AA4A827B6FBD83D2AC1C828BF</Score>
          <IsSaveResponse>3E0D799AA4A827B6FBD83D2AC1C828BF</IsSaveResponse>
          <IsCompleted>3E0D799AA4A827B6FBD83D2AC1C828BF</IsCompleted>
          <BeginTime>292521C3B757787BCC86F43A2665BD99 754625A8E451373DBD42612960AC9A27</BeginTime>
        </SetListeningResponseInformation>
      </soap:Body>
    </soap:Envelope>
###### Decoded
    {
      Username: "20162180044",
      Password: "20162180044",
      UserID: "9083",
      UserNumber: "05D62FBF-6139-4D1A-B52C-C306ABFB1F97",
      SectionID: "3619",
      SubSectionID: "0",
      Score: "0",
      IsSaveResponse: "0",
      IsCompleted: "0",
      BeginTime: "2016-11-16 12:41:51"
    }

#### Response
##### Example
  	<?xml version="1.0" encoding="utf-8"?>
  	<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    	<soap:Body>
    		<SetListeningResponseInformationResponse xmlns="http://www.open.com.cn">
        	<SetListeningResponseInformationResult>69CA112421D2A3A00642664099C2391A</SetListeningResponseInformationResult>
    		</SetListeningResponseInformationResponse>
    	</soap:Body>
  	</soap:Envelope>
###### Decoded
    {
      SetListeningResponseInformationResult: 1
    }
##### Handle
###### SetListeningResponseInformationResult
* 1 -> success
* else -> fail
