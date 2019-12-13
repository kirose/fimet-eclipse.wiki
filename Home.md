# FINANTIAL MESSAGE TRANSFER 2.0.7

![fimet_logo](https://user-images.githubusercontent.com/6531429/70768753-2b461080-1d2c-11ea-930d-166f830c3516.png)

FIMET is an project developed in eclipse and for eclipse, the project is aimed at those who work with the ISO8583.

FIMET is implemented on eclipse 2018-12

## FIMET features
* **Parsers:** creation of ISO8583 parsers
* **Sockets:** creation of sockets and possible connection
* **Simulators:** for acquirers and issuers
* **Use Cases:** abstraction of an ISO8583 message
* **Converters:** convertion between ASCII, EBCDIC, HEX, Binary
* **Report:** for display the results of use cases execution

## Libraries used

* **GSON** for convert ISO8583 to JSON
* **ORMLITE** for persist field formats
* **POI** for excel reports
* **JCRAFT** for ftp connections (used for download remote files over a FTP server)
* [**Json-Eclipse-Plugin**](https://github.com/boothen/Json-Eclipse-Plugin/pulse) used with Use Case Editor 
