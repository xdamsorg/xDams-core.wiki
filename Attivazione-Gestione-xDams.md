Nella versione 3.0.0 di xDams è disponibile la gestione degli utenti su database extraway
Per abilitarla è necessario modificare all'interno del file xDams/WEB-INF/spring/security/securityCustom.xml
da:
` <b:bean id="authenticationType" class="org.xdams.security.AuthenticationType">
  <b:property name="loadUserSpeedUp" value="true"/>
  <b:property name="allowAutoLogin" value="false"/> <!-- true attiva l'autologin per il solo utente guest/guest che deve essere opportunamente configurato nella visualizzazione degli archivi-->
  <!-- <b:property name="loadUserType" value="xDams-basic"/> --> <!-- xDams-basic e xDams-xway -->
  <!-- <b:property name="loadUserType" value="xDams-xway"/> --> <!-- xDams-basic e xDams-xway -->
  <!-- <b:property name="archiveXWAY" ref="archiveXWAY"/> --> <!-- xDams-basic e xDams-xway -->
 </b:bean>`
a:
 `<b:bean id="authenticationType" class="org.xdams.security.AuthenticationType">`
  `<b:property name="loadUserSpeedUp" value="true"/>`
  `<b:property name="allowAutoLogin" value="false"/> <!-- true attiva l'autologin per il solo utente guest/guest che deve essere opportunamente configurato nella visualizzazione degli archivi-->`
  `<!-- <b:property name="loadUserType" value="xDams-basic"/> --> <!-- xDams-basic e xDams-xway -->`
   `<b:property name="loadUserType" value="xDams-xway"/>  <!-- xDams-basic e xDams-xway -->`
   `<b:property name="archiveXWAY" ref="archiveXWAY"/> <!-- xDams-basic e xDams-xway -->`
 `</b:bean>`