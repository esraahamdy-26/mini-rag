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
