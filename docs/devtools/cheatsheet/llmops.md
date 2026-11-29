[:material-arrow-left: Back to CheatSheets](/devtools/cheatsheet/)

# LLMOps
Basic Linux commands.

## LLMOps vs MLOps vs DevOps
```bash
DevOps : application code and configuration
MLOps (for Classic ML): Trained models, features and data pipelines
LLMOps (for LLM): Prompts, retrieval indexs, apdapters and config around the foundational model 
```
### Install LiteLLM


```bash

# install litellm 
> pip install 'litellm[proxy]' primsa
or 
> > pip install 'litellm[proxy]' primsa --break-system-packages

# start the litellm using the config.yaml file
> litellm --config config.yaml --port 4000

# create a postgres db container
> docker container run -itd --name postgres -e POSTGRES_USER=litellm -e POSTGRES_PASSWORD=litellm -e POSTGRES_DB=litellm -p 5432:5432 postgres:alpine

```
```bash
reset all env variables
source .env
set -a; source .env; set +a;
```




[:material-arrow-left: Back to CheatSheets](/devtools/cheatsheet/)