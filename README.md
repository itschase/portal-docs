# Portal Docs 

[![Docs: Generated records](https://img.shields.io/badge/Docs-Generated%20records-49566D?style=for-the-badge&labelColor=24283B)](docs/)
[![Support Chase on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Chase-A83B55?style=for-the-badge&logo=kofi&logoColor=white&labelColor=24283B)](https://ko-fi.com/itschase)
![Platform: Hugo](https://img.shields.io/badge/Platform-Hugo-6D4292?style=for-the-badge&labelColor=24283B&logo=hugo&logoColor=white)
[![Upstream: Portal Docs](https://img.shields.io/badge/Upstream-Portal%20Docs-315CA8?style=for-the-badge&labelColor=24283B&logo=github&logoColor=white)](https://github.com/battlefield-portal-community/portal-docs)
[![License: MIT](https://img.shields.io/badge/License-MIT-49566D?style=for-the-badge&labelColor=24283B)](LICENSE)

<p align="center"><img src="https://user-images.githubusercontent.com/22869882/172840336-7b48b7ca-63b4-4ca4-a054-3384547115da.png"> </p>


### Automated docs generation for [portal-helper](https://github.com/battlefield-portal-community/portal_helper) bot, 
### Uses github actions to compile the docs provided by https://portal.battlefield.com
#### Docs are saved in [docs](docs/) 
### Each doc follows the this class
```python
class CleanDoc(TypedDict):
    block_id: str
    block: str
    summary: str
    inputs: Optional[list]
    output: Optional[list]
```
