#addCar
Teenus autode lisamiseks

#Sisendandmed:
* apiToken - xs:string
* requestId - xs:string
* salesPersonId - xs:int
* car - tns:car

tns:car:
* id- xs:int
* salesPersonId- xs:int
* make- xs:string
* model- xs:string
* price- xs:int
* vin - xs:string
* productionYear - xs:int
* numberOfDoors - xs:int (2,3,4,5)
* odometer- xs:int

#Sisendpäring:

      <web:addCarRequest>
         <web:apiToken>333</web:apiToken>
         <web:requestId>123123</web:requestId>
         <web:salesPersonId>0</web:salesPersonId>
         <web:car>
            <web:make>Kia</web:make>
            <web:model>Rio</web:model>
            <web:vin>123123</web:vin>
            <web:productionYear>222</web:productionYear>
            <web:numberOfDoors>3</web:numberOfDoors>
            <web:odometer>123123123</web:odometer>
         </web:car>
      </web:addCarRequest>

#Väljundandmed:
* id- xs:int

#Väljund:

      <ns2:addCarResponse xmlns:ns2="http://kristjan.io/webService">
         <ns2:id>2</ns2:id>
      </ns2:addCarResponse>
