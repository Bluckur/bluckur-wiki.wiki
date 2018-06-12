# Rest Interface
De Explorer biedt vier REST endpoints:
1. Authentication Endpoint
2. Customer Endpoint
3. Product Endpoint
4. Purchase Endpoint

Enkele requests vereisen authenticatie. Deze methoden zijn aangemerkt met een *.

## Authentication Endpoint

| ID | Type | Path | Beschrijving |
| ----- | ----- | --------------------------------------------------------------- | -------------------------------- |
| AG1 | GET | /authentication/login?identifier=$identifier&password=$password | Een GET request om in te loggen. |

## Customer Endpoint

| ID | Type | Path | Beschrijving |
| ----- | ----- | --------------------------------------------------------------- | -------------------------------- |
| CG1* | GET | /customer/get/{publicKeyHash} | Een GET request om de leverinformatie van een customer op te vragen. |	

## Product Endpoint

| ID | Type | Path | Beschrijving |
| ----- | ----- | --------------------------------------------------------------- | -------------------------------- |
| PRG1 | GET | /product/get/all | Een GET request om alle producten op te halen. |
| PRG2 | GET | /product/get/{:id} | Een GET request om een product met een specifiek id op te halen. |
| PRP1* | POST | /product/add | Een POST request om een product toe te voegen. |
| PRP2* | POST | /product/update | Een POST request om een product te updaten. |

## Purchase Endpoint

| ID | Type | Path | Beschrijving |
| ----- | ----- | --------------------------------------------------------------- | -------------------------------- |
| PUG1 | GET | /purchase/get/all | Een GET request om alle purchase op te halen. |
| PUG2 | GET | /purchase/get/{id} | Een GET request om een purchase met een specifiek id op te halen. |
| PUG3 | GET | /purchase/get/by/{publishKeyHash} | Een GET request om een purchase met een specifieke publicKeyHash op te halen. |
| PUG4 | GET | /purchase/get/unprocessed | Een GET request om alle purchases die unprocessed zijn op te halen. |
| PUG5* | GET | /purchase/process/{id} | Een GET request welk een purchase op processed zet. |

