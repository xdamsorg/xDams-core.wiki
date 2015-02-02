Nella versione 3.0.0 (febbraio 2015) di xDams è disponibile la gestione degli utenti su database extraway
Per abilitarla è necessario modificare all'interno del file xDams/WEB-INF/spring/security/securityCustom.xml 

da: 

      <b:bean id="authenticationType" class="org.xdams.security.AuthenticationType"> 
       <b:property name="loadUserSpeedUp" value="true"/> 
       <b:property name="allowAutoLogin" value="false"/> 
       <!-- <b:property name="loadUserType" value="xDams-basic"/> -->
       <!-- <b:property name="loadUserType" value="xDams-xway"/> -->
       <!-- <b:property name="archiveXWAY" ref="archiveXWAY"/> -->
     </b:bean>
a:  

    <b:bean id="authenticationType" class="org.xdams.security.AuthenticationType">
        <b:property name="loadUserSpeedUp" value="true"/>
        <b:property name="allowAutoLogin" value="false"/>
        <b:property name="loadUserType" value="xDams-xway"/>
        <b:property name="archiveXWAY" ref="archiveXWAY"/>
    </b:bean> 

La proprietà "**archiveXWAY**" si riferisce al bean configurato in: 

    <b:bean id="archiveXWAY" class="org.xdams.user.bean.Archive">
        <b:property name="alias" value="xDamsUsers"/>
        <b:property name="host" value="127.0.0.1"/>
        <b:property name="pne" value="user"/>
        <b:property name="port" value="-1"/>
    </b:bean>

che può essere modificato a seconda dell'installazione.


