# Projeto Análise de Documentos Cartões

Este projeto foi desenvolvido em Python utilizando Streamlit para criar uma interface web simples e eficiente. Ele integra recursos do Azure, como Conta de Armazenamento e Documento Inteligente, para processar imagens de cartões.

## Como funciona

- O usuário faz upload de uma imagem de cartão diretamente no app Streamlit.
- A imagem é enviada para o Azure Blob Storage.
- O Azure Documento Inteligente realiza a análise, identifica e transcreve automaticamente os campos do cartão (nome do titular, banco emissor, validade, etc).
- O resultado da validação é exibido na tela com os dados extraídos.

## Exemplo de uso

O app apresenta um campo para anexar imagens. Após o upload, os dados do cartão são lidos e apresentados de forma validada:

<img width="752" height="815" alt="image" src="https://github.com/user-attachments/assets/cfbc0a0e-138b-4bd2-8299-8ac67958f91b" />

<!-- Substitua pelo caminho correto da imagem real ou por um link -->

```
Resultado da validação:

Cartão Válido

Nome do Titular: G. RAYMOND
Banco Emissor: None
Data de Validade: 12/20
```

## Tecnologias utilizadas

- Python
- Streamlit
- Azure Blob Storage
- Azure Documento Inteligente

---
Personalize conforme necessário e, se quiser, forneça um link ou caminho para a imagem real do exemplo.
