---SD---
* SD_Data_zadania
  * SD_RequestedDeliveryDate VBAK.VDATU :+1: 
* SD_Data_dokumentu_zlecenia_z_pozycji
  * SalesDocumentDate VBAK.AUDAT :+1: 
* SD_Data_powstania_pozycji
  * SD_CreationDate VBAP.ERDAT
* SD_Data_powstania 
  * SALESDOCUMENTHEADER_PRO - CreationDate- VBAK.ERDAT :+1: 
* SD_Data_dokumentu 
  * SALESDOCUMENTHEADER_PRO - SalesDocumentDate - VBAK.AUDAT :+1: 

***
---BD---
* BD_Data_Powstania
* BD_Data_dokumentu_faktury
* BD_Data_dokumentu_faktury_z_pozycji

***
---DD---
* DD_Data_Powstania
* DD_Data_doreczenia
* DD_Data_dostawy
* DD_Planowana_data_dostawy
* DD_Data_zwrotu

***
---Pełen obieg---
* RM_Data_Dokumentu_Materialowego
* RM_Data_ksiegowania
* Data_Powstania_Zapotrzebowania