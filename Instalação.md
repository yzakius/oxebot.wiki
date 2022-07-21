## Via Poetry

### Clonar o repositório 

```bash
git clone https://github.com/yzakius/oxebot.git
```

### Instalar o Projeto

```bash
cd oxebot

poetry install
```

### Adicionar Chave da API do BOT

```bash
cp contrib/env-sample src/oxebot/.env
```

Coloque a sua chave dentro de `src/oxebot/.env`

### Rodar o BOT

```bash
python src/oxebot/oxebot.py
```

## Via PIP

### Clonar o repositório 

```bash
git clone https://github.com/yzakius/oxebot.git
```

### Criar o Ambiente Virtual

```bash
cd oxebot

python -m venv .venv

source .venv/bin/activate
```

### Instalar Dependências

```bash
pip install -r requirements.txt
```

### Adicionar Chave da API do BOT

```bash
cp contrib/env-sample src/oxebot/.env
```

Coloque a sua chave dentro de `src/oxebot/.env`

### Rodar o BOT

```bash
python src/oxebot/oxebot.py
```
