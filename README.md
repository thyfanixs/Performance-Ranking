# 📊 Power BI Performance Ranking & Image Automation

Este projeto consiste em um Dashboard de Performance de equipe desenvolvido no **Power BI**, com foco em UX (User Experience) e portabilidade de dados. 

O diferencial técnico deste projeto foi a implementação de um script em **Python** para automatizar o tratamento de imagens, eliminando a dependência de hospedagem externa (como Google Drive ou SharePoint) e garantindo carregamento instantâneo.

## 🚀 O Desafio

O objetivo era criar um ranking visual onde a foto de cada colaborador aparecesse ao lado de seus KPIs. As abordagens tradicionais apresentavam problemas:
- **Links externos (Drive/Web):** Frequentemente quebram, exigem autenticação complexa ou demoram para carregar no Power BI Service.
- **Manutenção manual:** Subir fotos uma a uma é inviável em escala.

## 💡 A Solução

Utilizei **Python** para processar as imagens localmente e convertê-las para strings **Base64**. Isso permite que a imagem seja armazenada diretamente no *dataset* do Power BI como texto, tornando o relatório 100% portável e offline-ready.

### Fluxo da Automação:
1.  **Input:** Pasta local contendo as fotos dos colaboradores (ex: `id_funcionario.jpg`).
2.  **Processamento (Python):**
    - Redimensionamento das imagens (para otimizar performance e não estourar o limite de caracteres da célula).
    - Conversão binária para string Base64.
    - Adição do prefixo necessário para leitura HTML (`data:image/jpeg;base64,...`).
3.  **Output:** Geração de um arquivo Excel/CSV pronto para importação no Power BI.
4.  **Power BI:** A coluna de texto é categorizada como "URL da Imagem", renderizando a foto automaticamente.

## 🛠️ Tecnologias Utilizadas

- **Power BI:** Visualização de dados, DAX para cálculo de ranking e modelagem.
- **Python:** Scripting e automação.
- **Bibliotecas Python:** `pandas` (manipulação de dados), `base64` (encoding), `PIL` (tratamento de imagem/redimensionamento).

## 📄 Exemplo do Script (Snippet)

Abaixo, um trecho da lógica utilizada para a conversão das imagens:

```python
import base64
import os
import pandas as pd
from PIL import Image
from io import BytesIO

def image_to_base64(image_path):
    # Abre a imagem e redimensiona para thumbnail (otimização)
    with Image.open(image_path) as img:
        img = img.resize((150, 150)) # Ajuste de tamanho para performance
        buffered = BytesIO()
        img.save(buffered, format="JPEG")
        img_str = base64.b64encode(buffered.getvalue()).decode("utf-8")
    return f"data:image/jpeg;base64,{img_str}"

# O script itera sobre a pasta, gera o código e exporta para CSV
# ...
