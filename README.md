# mini-rag

This is a minimal implementation of the RAG model for question answering.

## Requirements

- python 3.11 

### (optional) Setup your command line for better readability 

```bash
function prompt { "[$(Get-Location)]`n> " }
```

or

```bash
function prompt {
    $venv = if ($env:VIRTUAL_ENV) { "($([System.IO.Path]::GetFileName($env:VIRTUAL_ENV))) " } else { "" }
    "$venv[$(Get-Location)]`n> "
}
```


## Installation

### Install the required packages

```bash
pip install -r requirements.txt  
```

### Setup the environment variables

```bash
cp .env.example .env  
```

Set your environment variables in the '.env' file. Like 'OPEN_API_KEY' value.

### Run fast api server
```bash
 uvicorn main:app --reload  
```

