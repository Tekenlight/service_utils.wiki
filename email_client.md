email client for evlua platform. Implements SMTP client protocol to connect and send messages to email service providers.  

Currently supports gmail

## Synopsis
### Currently supported SMTP services
```
"gmail_tls", Secure gmail service
```

### Configuration
Parameters necessary to make a SMTP connection can be kept along with product specific parameters. The following gives an illustration of a similar parameter file **smtp_params.lua**
```
local smtpp = require('service_utils.db.client_params');

local p = {
    INFO_EMAIL_CLIENT = {
        client_type = 'smtp',
        handler = 'service_utils.SMTP.email_client',
        params = {'smtp.gmail.com', '587', 'gmail_tls', 'info@tekenlight.com', 'Tekenlight@1', 'Tekenlight Info'},
    },
};

local smtp_client_params = smtpp.new(p);

return smtp_client_params;
```

### Initialization
```
local smtp\_params = require('smtp\_params');
local smtp\_conn\_params = smtp\_params.client\_params.INFO\_EMAIL\_CLIENT;

local email\_client = require(smtp\_conn\_params.handler);
```

### email message schema
```
<xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
targetNamespace="http://evpoco.tekenlight.org" xmlns:ns="http://evpoco.tekenlight.org">
    <xsd:simpleType name="email_id_type">
        <xsd:annotation>
            <xsd:documentation>
                <description>RFC 3696
                </description>
            </xsd:documentation>
        </xsd:annotation>
        <xsd:restriction base="xsd:token">
            <xsd:maxLength value="320"/>
            <xsd:pattern value="([0-9a-zA-Z]([-.\w]*[0-9a-zA-Z])*@([0-9a-zA-Z][-\w]*[0-9a-zA-Z]\.)+[a-zA-Z]{2,9})"/>
        </xsd:restriction>
    </xsd:simpleType>

    <xsd:simpleType name="user_name_type">
        <xsd:annotation>
            <xsd:documentation>
                <description></description>
            </xsd:documentation>
        </xsd:annotation>
        <xsd:restriction base="xsd:token">
            <xsd:maxLength value="256"/>
        </xsd:restriction>
    </xsd:simpleType>

    <xsd:simpleType name="recipient_type_type">
        <xsd:annotation>
            <xsd:documentation>
                <description></description>
            </xsd:documentation>
        </xsd:annotation>
        <xsd:restriction base="xsd:float">
            <xsd:pattern value="([0-9]+)"/>
			<xsd:enumeration value="0"/>
			<xsd:enumeration value="1"/>
			<xsd:enumeration value="2"/>
        </xsd:restriction>
    </xsd:simpleType>

	<xsd:complexType name="recipient_dtls_type">
		<xsd:sequence>
			<xsd:element name="address" type="ns:email_id_type"/>
			<xsd:element name="recipient_type" type="ns:recipient_type_type"/>
			<xsd:element name="real_name" type="xsd:token" minOccurs="0"/>
		</xsd:sequence>
	</xsd:complexType>

	<xsd:complexType name="attachment_dtls_type">
		<xsd:sequence>
			<xsd:element name="name" type="xsd:token"/>
			<xsd:element name="data" type="xsd:hexBinary"/>
			<xsd:element name="content_type" type="xsd:token"/>
		</xsd:sequence>
	</xsd:complexType>

    <xsd:group name="email_message_elements">
        <xsd:sequence>
            <xsd:element name="from" type="ns:email_id_type"/>
			<xsd:element name="password" type="xsd:string"/>
			<xsd:element name="sender_name" type="ns:user_name_type" minOccurs="0"/>
			<xsd:element name="recipients" type="ns:recipient_dtls_type" maxOccurs="unbounded"/>
			<xsd:element name="subject" type="xsd:token"/>
			<xsd:element name="message_body" type="xsd:string"/>
			<xsd:element name="attachments" type="ns:attachment_dtls_type" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:group>

	<xsd:complexType name="email_message_type">
		<xsd:group ref="ns:email_message_elements"/>
	</xsd:complexType>

	<xsd:element name="email_message" type="ns:email_message_type"/>
</xsd:schema>
```

## Methods

### email\_client:sendmail(email\_service, email\_message);
> ###### DESCRIPTION :
> Sends an email message to the destination. The message body
>
> ###### PARAMETERS :
> email\_service : string, currently only "gmail\_tls" is a valid value   
> email\_message : table, the structure is as per email\_client in the above [XSD](https://github.com/Tekenlight/service_utils/wiki/email_client#email-message-schema). Note: management of lua table using XSD schems is supported via [lua\_schema](https://github.com/Tekenlight/lua_schema)
> 
> ###### RETURN :
> flag: boolean, true if successful, false otherwise  
>
> ###### ERROR :
> Any exceptions can be caught using pcall/xpcall mechanism

