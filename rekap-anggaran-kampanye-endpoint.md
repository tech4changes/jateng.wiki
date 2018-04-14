# rekap.anggaran.kampanye endpoint
### contoh request
`curl -X get http://api.pemiluapi.org/pilgubjateng/api/v1/rekap.anggaran.kampanye`

### contoh keluaran
```json
[
    {
        "Anggaran Disetujui": "992.241.792.000,00", 
        "Nomor NHPD": "120/39 TAHUN 2017 dan 66/PP.01.3-NPHD/33/Prov/VII/2017", 
        "Satker": "JAWA TENGAH", 
        "Tanggal ": "25/07/2017", 
        "Usulan Anggaran 2018": "1.131.467.752.475,00", 
        "ra20018": {
            "Termin I": "2.153.186.000", 
            "Termin II": "20.100.855.500", 
            "Termin III": 0, 
            "Total": "22.254.041.500"
        }, 
        "ra2017": {
            "Termin I": "2.153.186.000,00", 
            "Termin II": "0", 
            "Termin III": 0, 
```