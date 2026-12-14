# Portal Docs 

[![Use: Generate docs + build with Hugo](https://img.shields.io/badge/Use-Generate%20docs%20%2B%20build%20with%20Hugo-176B70?style=for-the-badge&labelColor=24283B&logo=hugo&logoColor=white)](cloudflare_pages_build.sh)
[![Build target: Cloudflare Pages](https://img.shields.io/badge/Build%20target-Cloudflare%20Pages-9A4C17?style=for-the-badge&labelColor=24283B&logo=cloudflare&logoColor=white)](cloudflare_pages_build.sh)
[![Docs: Generated records](https://img.shields.io/badge/Docs-Generated%20records-49566D?style=for-the-badge&labelColor=24283B)](docs/)
[![kofi: buy me a coffee](https://img.shields.io/badge/kofi-buy%20me%20a%20coffee-blue?style=for-the-badge)](https://ko-fi.com/itschase)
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
