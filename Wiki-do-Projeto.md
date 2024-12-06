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