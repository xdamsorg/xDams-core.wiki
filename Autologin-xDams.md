Nella versione 3.0.0 (febbraio 2015) di xDams è disponibile l'autologin per l'utente guest, opportunamente configurato all'interno degli utenti. 

Per abilitarlo è necessario modificare all'interno del file xDams/WEB-INF/spring/security/securityCustom.xml 
il parametro "**allowAutoLogin**" a **true** 

da: 

       <b:property name="allowAutoLogin" value="false"/> 
a: 
 
       <b:property name="allowAutoLogin" value="true"/>

In questo modo sarà possibile accedere utilizzando il seguente link: 

http://localhost:8080/xDams/autologin/xdams.org/guest/signup 

più genericamente: 

http://localhost:8080/xDams/autologin/{account}/{userGuest}/signup

