# LinkedIn Profile Scraper & Auto Connect

Aplicação web em Python (Flask + Playwright) que busca perfis do LinkedIn por cargo, extrai os dados de cada perfil, baixa o PDF e, em uma segunda etapa, envia convites de conexão para a lista gerada.

> **Aviso.** Automatizar o acesso ao LinkedIn (coleta de dados e envio de convites) pode violar os [Termos de Uso](https://www.linkedin.com/legal/user-agreement) da plataforma e levar à restrição ou ao bloqueio da conta. Os perfis coletados são dados pessoais e estão sujeitos à LGPD. Este projeto foi feito para estudo de automação de navegador: use com responsabilidade, em pequena escala e por sua conta e risco.

## Sobre

A aplicação tem uma interface web com duas abas:

1. **Scraping:** faz login com a conta configurada, pesquisa pessoas pelo termo digitado (por exemplo, "Desenvolvedor Python"), abre cada perfil encontrado na página de resultados, extrai os dados, salva o perfil em PDF pela opção "Salvar como PDF" do próprio LinkedIn e disponibiliza o resultado em JSON e em um `.zip` com os PDFs.
2. **Conexão:** recebe o JSON gerado na etapa anterior, valida o arquivo, abre cada perfil e envia o convite de conexão pelo botão "Adicionar" > "Enviar sem nota", registrando sucessos, falhas e perfis pulados.

As duas tarefas rodam em segundo plano (uma `thread` por processo) e a interface consulta o progresso periodicamente.

## Funcionalidades

### Scraping de perfis

- Busca de pessoas por cargo ou profissão.
- Coleta os perfis listados na primeira página de resultados da busca.
- Extrai de cada perfil: nome, headline, localização, "Sobre", experiências, formação acadêmica, licenças e certificados, competências (até 50, sem repetição), idiomas, projetos e número de recomendações.
- Baixa o PDF de cada perfil em `linkedin_profiles/`.
- Salva o JSON em `temp_results/` e permite baixar o JSON (como `.txt`) e os PDFs (como `.zip`).
- Rolagem e pausas aleatórias entre as ações.
- Modo com o navegador oculto (padrão) ou visível.
- Capturas de tela de depuração em `screenshots/` quando o botão de PDF não é encontrado.

### Conexão automática

- Upload de arquivo `.json` ou `.txt` com a lista de perfis.
- Validação: o arquivo precisa ser uma lista JSON e cada perfil precisa ter o campo `url`.
- Envio de convite sem nota para cada perfil.
- Relatório por perfil com o status `success`, `failed` ou `skipped` (botão "Adicionar" ausente, por exemplo quando já existe conexão).
- Pausa aleatória de 3 a 5 segundos entre perfis.

## Rotas da aplicação

| Método | Rota | O que faz |
| --- | --- | --- |
| GET | `/` | Interface web |
| POST | `/start_scraping` | Inicia a coleta. Corpo: `search_term`, `show_browser` |
| GET | `/status` | Progresso e dados da coleta em andamento |
| GET | `/download_json` | Baixa o resultado da coleta |
| GET | `/download_pdfs` | Baixa os PDFs em um `.zip` |
| POST | `/upload_json` | Envia e valida o arquivo de perfis (campo `file`) |
| POST | `/start_connections` | Inicia o envio de convites. Corpo: `file_path`, `show_browser` |
| GET | `/connection_status` | Progresso e resultado dos convites |

## Dados extraídos

Formato de cada perfil no JSON (campos sem informação vêm como `"N/A"`):

```json
{
  "name": "Nome Completo",
  "headline": "Cargo/Descrição",
  "location": "Cidade, País",
  "about": "Texto da seção Sobre",
  "url": "https://www.linkedin.com/in/perfil",
  "experiences": [
    {
      "title": "Cargo",
      "company": "Empresa",
      "date_range": "jan 2020 - o momento",
      "location": "Cidade",
      "description": "Descrição"
    }
  ],
  "education": [{ "school": "Instituição", "degree": "Curso", "date_range": "2018 - 2022" }],
  "certifications": [{ "name": "Certificado", "issuer": "Emissor", "issue_date": "Data" }],
  "skills": ["Python", "JavaScript"],
  "languages": [{ "language": "Inglês", "proficiency": "Nível" }],
  "projects": [{ "name": "Projeto", "description": "Descrição" }],
  "recommendations_count": "10",
  "pdf_downloaded": true
}
```

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Python 3 | Linguagem |
| Flask 3.0 | Servidor web e rotas |
| Playwright 1.40 (Chromium) | Automação do navegador |
| python-dotenv | Leitura das credenciais do `.env` |
| HTML, CSS e JavaScript | Interface (`templates/index.html`) com ícones do Font Awesome |

## Como rodar

Pré-requisitos: Python 3.8 ou mais novo e uma conta no LinkedIn.

1. Clone o repositório e instale as dependências:

   ```bash
   git clone https://github.com/JhonathannHenrique/Linkedin-Profile-Scraping.git
   cd Linkedin-Profile-Scraping
   pip install -r requirements.txt
   playwright install chromium
   ```

2. Crie um arquivo `.env` na raiz com as variáveis abaixo (o `.env` já está no `.gitignore`; nunca o versione):

   ```env
   LINKEDIN_USER=
   LINKEDIN_PASS=
   ```

3. Inicie a aplicação:

   ```bash
   python app.py
   ```

4. Acesse `http://localhost:5000`.

### Observações de funcionamento

- **Idioma:** os seletores procuram textos em português ("Sobre", "Experiência", "Mais", "Salvar como PDF", "Adicionar", "Enviar sem nota"). A conta precisa estar com o LinkedIn em português.
- **Navegador:** no Windows, se o Google Chrome estiver instalado no caminho padrão, ele é usado; caso contrário, o Chromium do Playwright.
- **Login:** depois de enviar e-mail e senha, a aplicação espera até 30 segundos pelo feed. Se o LinkedIn pedir verificação em duas etapas ou CAPTCHA, marque a opção de mostrar o navegador e conclua a verificação manualmente dentro desse tempo.
- **Seletores:** o LinkedIn muda o HTML com frequência; se a extração ou o botão de PDF pararem de funcionar, os seletores em `app.py` precisam ser atualizados.
- A aplicação roda com `debug=True`, adequado apenas para uso local.

## Estrutura de pastas

```
.
├── app.py                 # Backend Flask, coleta e envio de convites
├── requirements.txt
├── templates/
│   └── index.html         # Interface com as abas Scraping e Conexão
│
│   # Criadas ao executar (não versionadas):
├── linkedin_profiles/     # PDFs dos perfis
├── temp_results/          # JSON gerados e arquivos enviados
└── screenshots/           # Capturas de depuração
```

## Problemas comuns

| Sintoma | O que fazer |
| --- | --- |
| `ModuleNotFoundError: No module named 'flask'` | Rode `pip install -r requirements.txt` |
| Erro dizendo que o navegador do Playwright não está instalado | Rode `playwright install chromium` |
| Tempo esgotado no login | Confira o `.env` e use o modo visível para resolver verificação ou CAPTCHA |
| "Não foi possível detectar resultados de busca" | O layout da busca mudou ou não houve resultados; teste com o navegador visível |

## Uso responsável

- Respeite os Termos de Uso do LinkedIn e a LGPD; não use os dados coletados para spam nem os compartilhe.
- Prefira volumes pequenos e uma conta de testes: automação pode resultar em bloqueio temporário ou permanente.
- O autor não se responsabiliza por bloqueios de conta ou pelo uso indevido da ferramenta.

## Autor

**Jhonathan Henrique**

- Site: [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br)
- LinkedIn: [linkedin.com/in/jhonathannhenrique](https://www.linkedin.com/in/jhonathannhenrique/)
