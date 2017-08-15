Welcome to the posh-cef wiki!

For installation instructions, visit the module page in the Powershell Gallery at: https://www.powershellgallery.com/packages/posh-cef/0.9.0 


This module will help generate CEF (Common Event Format) messages that comply with the CEF specification: 
https://www.bing.com/search?q=commoneventformatv23.pdf

- Each CEF header field and extension field is enabled as a parameter for New-CEFMessage. 
- The CEF header parameters are mandatory (because the CEF header is a mandatory part of a CEF message), while the CEF extension parameters are optional (because the CEF extension is an optional part of a CEF message. 
- The New-CEFMessage parameter names exactly match the "CEF Key Name" in the CEF spec document and if the key name has a "Full Name" in the spec document, that is also available as an alias for the parameter. 
- The parameter validations built in to the New-CEFMessage cmdlet for each parameter will ensure that the field adheres to the spec, such as ensuring the strings are not longer than the "Length" specified in the spec document. 

Example: If you want to generate a CEF message with the extension 'act' specified, you could achieve this in either of two ways, by specifying the -act parameter, or by specifying the -deviceAction alias (for the -act parameter):
    
     New-CEFMessage -DeviceVendor 'Contoso' -DeviceProduct 'MyPowershellScript' -DeviceVersion '1.0' -DeviceEventClassId 'Alert' -Name 'Something bad was detected.' -Severity 10 -externalId 12345 -src 192.168.1.1 -deviceDirection Outbound -act 'Blocked' -spriv 'Administrator' -Type Base -In 6213467 -dmac '01-23-45-67-89-AF' -cfp1 3.141592653589 -CustomExtensionRawString 'MyCustomKeyName=MyValue'

or

      New-CEFMessage -DeviceVendor 'Contoso' -DeviceProduct 'MyPowershellScript' -DeviceVersion '1.0' -DeviceEventClassId 'Alert' -Name 'Something bad was detected.' -Severity 10 -externalId 12345 -src 192.168.1.1 -deviceDirection Outbound -deviceAction 'Blocked' -spriv 'Administrator' -Type Base -In 6213467 -dmac '01-23-45-67-89-AF' -cfp1 3.141592653589 -CustomExtensionRawString 'MyCustomKeyName=MyValue'
