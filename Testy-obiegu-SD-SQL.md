# 1. Testy faktur:
SELECT COUNT(*) FROM (
select distinct "BillingDocument" from "sap.hba.ecc/BillingDocumentItem"
where "CreationDate" >= '20150101')
;
SELECT COUNT(*) FROM (
select distinct "BillingDocument" from "sap.hba.ecc/BillingDocumentHeader"
where "CreationDate" >= '20150101')
;
select h."BillingDocument", h."CreationDate", i."CreationDate" from "sap.hba.ecc/BillingDocumentHeader" h
left outer join "sap.hba.ecc/BillingDocumentItem" i on
h."CreationDate" >= '20150101' and 
h."BillingDocument" = i."BillingDocument" and h."SAPClient" = i."SAPClient"
where h."CreationDate" != i."CreationDate"
# 2. Testy dostaw:
select k.vbeln,s.posnr, TO_DATE(k.erdat) as "Data dokumentu", TO_DATE(s.erdat) as "Data pozycji" from likp k
left outer join lips s on
k.VBELN = s.VBELN and k.mandt = s.mandt
where k.erdat != s.erdat
or k.vbeln = null 
# 3. Testy zleceń:
SELECT COUNT(*)FROM
(
SELECT  DISTINCT "SD_Numer_zlecenia"
FROM "_SYS_BIC"."POLKOMTEL.DEVELOPMENT.Logistyka.Sprzedaz/PELENOBIEG_PIERWOTNY_LOGISTYKA" 
('PLACEHOLDER' = ('$$Od$$', '2015-01-01'), 'PLACEHOLDER' = ('$$Do$$', '2015-01-31')) 
WHERE 
"SD_Kategoria_dokumentu" !='A' 
and "SD_Kategoria_dokumentu" !='B' 
and "SD_Kategoria_dokumentu" !='G')
;

SELECT SUM("SD_Cena_netto_wartosc")FROM
(
SELECT  "SD_Cena_netto_wartosc"
FROM "_SYS_BIC"."POLKOMTEL.DEVELOPMENT.Logistyka.Sprzedaz/PELENOBIEG_PIERWOTNY_LOGISTYKA" 
('PLACEHOLDER' = ('$$Od$$', '2015-01-01'), 'PLACEHOLDER' = ('$$Do$$', '2015-01-31')) 
WHERE 
"SD_Kategoria_dokumentu" !='A' 
and "SD_Kategoria_dokumentu" !='B' 
and "SD_Kategoria_dokumentu" !='G');
