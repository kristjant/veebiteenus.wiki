#getCar
Teenus autode pärimiseks

#Sisendandmed:
* apiToken - xs:string
* requestId - xs:string
* id - xs:int - Optional
* make - xs:string - Optional
* model - tns:string - Optional
* salesPersonId - xs:int - Optional


#Sisendpäring:

<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:web="http://kristjan.io/webService">
   <soapenv:Header/>
   <soapenv:Body>
      <web:getCarRequest>
         <web:apiToken>333</web:apiToken>
         <web:requestId>qweqwe</web:requestId>
         <!--Optional:-->
         <web:id>0</web:id>
         <!--Optional:-->
         <web:make>?</web:make>
         <!--Optional:-->
         <web:model>?</web:model>
         <!--Optional:-->
         <web:salesPersonId>0</web:salesPersonId>

      </web:getCarRequest>
   </soapenv:Body>
</soapenv:Envelope>

#Väljundandmed:
* id- xs:int
* salesPersonId- xs:int
* make- xs:string
* model- xs:string
* price- xs:int
* vin - xs:string
* productionYear - xs:int
* numberOfDoors - xs:int (2,3,4,5)
* odometer- xs:int

#Väljund:

      <ns2:getCarResponse xmlns:ns2="http://kristjan.io/webService">
         <ns2:car>
            <ns2:id>0</ns2:id>
            <ns2:salesPersonId>0</ns2:salesPersonId>
            <ns2:make>Ford</ns2:make>
            <ns2:model>Mondeo ST</ns2:model>
            <ns2:vin>testVin</ns2:vin>
            <ns2:productionYear>1995</ns2:productionYear>
            <ns2:numberOfDoors>3</ns2:numberOfDoors>
            <ns2:odometer>12345</ns2:odometer>
         </ns2:car>
      </ns2:getCarResponse>

