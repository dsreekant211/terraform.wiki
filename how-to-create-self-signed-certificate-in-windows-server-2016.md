**_**How to create self signed certificate in windows server 2016**_**


1.Open the Internet information services (IIS) Manager   
2.Click on server  click on Server Certificates right pane click on self signed certificate

3.In popup window give name for the certificate  select certificate store for the new certificate.
4.Open mmc in pop up window   click file  click add or remove snap-ins
   Click on Certificates  ckick finish
5.After in right pane  click certificates drop down click drop down trusted root certificate  click certificate name we created  right click select export   click next click “yes, export the  private key click 2 times next  create password  save the certificate
 6.Select the saved certificate  right click open  select the certificate location click on install certificate 
7.Now open  information services (IIS) Manager  click on sites  click default website  in right pane click on bindings  add port 443 ……….  
****