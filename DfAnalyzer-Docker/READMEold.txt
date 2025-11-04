# DfAnalyzer com Docker

**PASSO 1:** baixar todos os arquivos da pasta https://drive.google.com/drive/folders/1Z6MrGZT8KbGDjGxb4ampzg6Z4becLwD5?usp=sharing

**PASSO 2:** fazer build da imagem

```bash
docker build --tag dfanalyzer .
```

**PASSO 3:** subir o container com docker-compose

```bash
docker compose up dfanalyzer
```

**PASSO 4 _(opcional)_:** para os clientes (caso distribuído), lembrar de configurar a variável de ambiente DFA_URL no docker-compose.yaml

```	
	[...]
	client:
		[...]
		environment:
			- DFA_URL=http://localhost:22000
		[...]
```

--------------------------------------------
#Acessar o cluster

**listar containeres**
docker ps

**Acessar o container**
docker exec -it dfanalyzer-docker-dfanalyzer-1 bash


**Acessar o monetdb dentro do cluster**
mclient -u monetdb -d provenance
