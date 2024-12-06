# Fiscal FM

## Breve Descrição

Este programa é uma ferramenta que utiliza a API do Last FM para criar um dataset abrangente com os registros de músicas ("scrobbles") de um usuário e de seus amigos (usuários que ele segue). A partir desse dataset, a ferramenta também pode gerar playlists personalizadas com base nas estatísticas obtidas, integrando-se à API do Spotify.

Projetada principalmente para estudantes de ciência de dados e programadores iniciantes, a ferramenta oferece uma forma prática de explorar estatísticas avançadas sobre hábitos musicais, indo além das funcionalidades nativas do Last FM e Spotify.

Atualmente, o programa é parte de um projeto maior, cujo objetivo final é desenvolver uma interface amigável para visualização de estatísticas musicais aprimoradas, tornando a aplicação acessível até mesmo para usuários sem experiência em programação.

Ressalva: Para usar o programa, é necessário possuir chaves de API tanto do Last FM quanto do Spotify.

## Cenários Positivos

### Cenário Positivo 1

João, um estudante de ciência de dados, usa o programa para analisar seus hábitos musicais e dos amigos que ele segue no Last FM. Ele insere seu username e o programa cria automaticamente um dataset com todos os seus "scrobbles" e os dos amigos. Com as visões SQL já preparadas, João rapidamente obtém estatísticas, como os artistas mais ouvidos por ele e pelo grupo, e cria uma playlist personalizada no Spotify com base nos artistas mais populares entre seus amigos. João exporta os dados para apresentar em um trabalho acadêmico sobre comportamento musical.

### Cenário Positivo 2

Ana é uma programadora iniciante que quer explorar mais sobre seus hábitos musicais. Ela utiliza o programa para criar um dataset dos "scrobbles" dela e dos amigos no Last FM. Depois de gerar as playlists, Ana descobre novas músicas que são populares entre seus amigos, mas que ela nunca ouviu antes. Ela utiliza essas descobertas para montar uma playlist de "músicas não ouvidas" no Spotify e compartilha com os amigos.
Cenários Negativos (limitações ou falhas esperadas)

### Cenário Negativo 1

Carlos utiliza o programa para atualizar seu dataset. Durante o processo, ele percebe que os números de "scrobbles" no banco não batem com os dados totais exibidos no Last FM. O programa avisa que há inconsistência para certos usuários e sugere rodar o script que deleta todos os scrobbles e os coleta novamente. Carlos segue as instruções e resolve o problema, mas se sente frustrado por precisar repetir a coleta completa.
Cenário Negativo 2

### Cenário Negativo 2

Maria, interessada em explorar mais sobre gêneros musicais, utiliza o programa para criar um dataset. Contudo, ao explorar as informações, percebe que o dataset não inclui o gênero das músicas, apenas dados sobre o artista, o álbum e o nome da música. Sem essa funcionalidade, ela não consegue criar as visualizações que imaginava. O programa não a atende completamente, mas Maria espera que futuras versões incluam a opção de capturar informações de gênero.

## Documentação Técnica do Projeto

### Especificação de Requisitos Funcionais e Não-Funcionais

#### Requisitos Funcionais
1. **Coleta de scrobbles do Last FM:**
   - O programa permite a coleta automática de todos os registros de músicas (scrobbles) associados a um username fornecido.
   - Coleta também os scrobbles dos amigos (usuários seguidos pelo username).

2. **Geração de playlists personalizadas:**
   - É possível criar playlists no Spotify baseadas em estatísticas, como:
     - Artistas mais ouvidos por um grupo de amigos.
     - Músicas populares entre o grupo que o usuário ainda não ouviu.

3. **Notificação de inconsistências:**
   - Identifica diferenças entre os dados coletados e o total informado pelo Last FM.
   - Permite resolver inconsistências deletando e coletando novamente todos os scrobbles de um usuário.

4. **Consultas ao dataset:**
   - Visões prontas para consultas frequentes.
   - Possibilidade de criar consultas personalizadas em SQL para explorar os dados.

#### Requisitos Não-Funcionais
1. **Desempenho:**
   - Tempo máximo para coleta de scrobbles dentro dos limites de requisições por minuto das APIs.

2. **Confiabilidade:**
   - A coleta incremental pode apresentar inconsistências, mas o programa oferece mecanismos para mitigar esse problema.

3. **Dependências:**
   - Necessário possuir chaves de acesso às APIs do Last FM e Spotify.
   - Conexão ativa com a internet para comunicação com as APIs.

4. **Interação:**
   - Usuários precisam de conhecimento básico de SQL para explorar o dataset.

---

### Descrição da Arquitetura e Dados

#### Arquitetura do Software
- O programa segue uma estrutura modular:
  - **Módulo de Coleta:** Responsável por se comunicar com a API do Last FM e armazenar os scrobbles no banco de dados.
  - **Módulo de Análise:** Processa os dados coletados para gerar estatísticas e visões.
  - **Módulo de Integração com Spotify:** Cria playlists com base nas estatísticas.

#### Estrutura dos Dados
- **Banco de Dados:**
  - Tabelas contendo informações como:
    - Scrobbles (usuário, artista, álbum, música, data e horário do registro).
    - Relacionamentos entre usuários e amigos.

- **Dataset:**
  - Inclui apenas informações obtidas pela API (nome da música, álbum e artista).
  - Dados como gênero musical não estão disponíveis no momento.

---

### Descrição Funcional do Software

#### Inicialização
- O usuário fornece o username do Last FM e suas chaves de API.
- Configure as credenciais no arquivo `constantes.py`. Isso inclui:
  - `API_KEY` do Last FM.
  - `SPOTIFY_CLIENT_ID` e `SPOTIFY_CLIENT_SECRET` do Spotify.

#### Execução
- **Coleta de dados:**
  - Execute o script `main.py` para coletar os scrobbles dos usuários definidos em `LIST_OF_INITIAL_USERNAMES` no arquivo `constantes.py`. Comando:
    ```bash
    python main.py
    ```
- **Processamento:**
  - O script identifica inconsistências entre os dados coletados e os totais informados pela aplicação.
  - Gera visões estatísticas baseadas nos dados coletados.
- **Criação de playlists:**
  - Utilize o script `create_playlist.py` para gerar playlists no Spotify. Comando:
    ```bash
    python create_playlist.py "<nome_do_arquivo>" "<nome_da_playlist>" [<tipo>]
    ```
    - `tipo` (opcional):
      - `a`: Arquivos de artistas.
      - `t`: Arquivos de músicas (padrão).
      - `ki`: IDs obtidas do kworb.
      - `tm`: Todas as músicas de um artista.

#### Saída
- Um banco de dados atualizado com os scrobbles coletados.
- Playlists criadas diretamente no perfil do Spotify do usuário.

#### Erros e Notificações
- Erros como falta de argumentos ou limitações de requisições são reportados ao usuário com orientações de como proceder.

---

### Sobre o Código

1. **Linguagem de Programação:**
   - O programa foi desenvolvido em Python.

2. **Bibliotecas Utilizadas:**
   - Requests (para comunicação com as APIs).
   - Pandas (para manipulação de dados).
   - Spotipy (integração com a API do Spotify).

3. **Organização do Código:**
   - Segue o padrão PEP 8 para legibilidade.
   - Funções comentadas com explicações sobre suas entradas, saídas e propósito.

4. **Diretivas de Execução:**
   - Certifique-se de configurar as variáveis de ambiente com as chaves de API antes de executar o programa.
   - O programa deve ser executado em um ambiente com acesso à internet.

5. **Limitações:**
   - Dependência direta das APIs do Last FM e Spotify, sujeita a mudanças ou interrupções de serviço.
   - Ausência de interface gráfica no momento; todo o controle é feito via linha de comando.

