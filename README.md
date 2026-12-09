# STARDUST

Aplicação móvel Android nativa. Apresenta a API Astronomy Picture of the Day (APOD) da NASA. É possível explorar o arquivo histórico, imagem do dia e guardar imagens favoritas com notas pessoais. Possui acesso offline dos dados salvos como favoritos.

Curso de Mestrado em Engenharia Informática

Desenvolvimento para Dispositivos Móveis (DDM)

1º período de avaliação, 2026/2027

Docente José Carlos Bregieiro Ribeiro

Repositório: https://github.com/brunamichelecr/Stardust

## SOBRE A APLICAÇÃO

O Stardust consome a API APOD da NASA e organiza nos seguintes três separadores através de uma barra de navegação inferior:

**HOJE**
Apresenta a imagem ou vídeo do dia, título, data, explicação científica e crédito. Há também o ícone para favoritar essa imagem.

**ARQUIVO**
Apresenta um seletor de datas, limitado do início da APOD até hoje. Após selecionar a data, é possível visualizar o registro deste dia e também possui o ícone de favoritar.

**FAVORITOS**
Lista dos registros favoritos. É possível pesquisar por título, excluir favorito e acessar os detalhes. Esta opção do menú funciona sem internet.

No ecrã de favoritos é possível visualizar a imagem com zoom de pinça e arrastar. Também há um texto explicativo e editor de nota pessoal.

**TRADUÇÃO AUTOMÁTICA**
As explicações das imagens são fornecidas em inglês pela NASA. O Stardust traduz para o português no próprio aparelho, com o ML Kit Translation (Google), sem enviar o texto a nenhum servidor e sem chave API.

No ícone de menu da barra do topo, o utilizador seleciona 'Português' para traduzir ou 'inglês' para apresentar o texto original. A escolha fica guardada entre sessões. É traduzido o título e as explicações nos ecrãs. Na primeira utilização é preciso internet para descarregar o pacote de idiomas (cerca de 30MB). A aplicação mostra 'A traduzir...' enquanto isso acontece. Se a tradução falhar, aparece uma mensagem de erro com o botão 'Tentar de novo', e o texto original continua visível.



## Estados e erros
Todos os ecrãs que dependem da rede fazem o tratamento dos estados *a carregar*, *sucesso*, *vazio*, *não encontrado* (para data sem nenhum registro), e *erro* (para falha de rede ou no servidor). Apresenta mensagens legíveis para o utilizador.

## CRUD

**CREATE**
1. Guarda o registro favorito;
2. Cria uma nota do registro favorito.

**READ**
1. Lista os favoritos;
2. Pesquisa por títulos;
3. Abre o detalhe.

**UPDATE**
1. Edita a nota de um favorito.

**DELETE**
1. Remove um favorito;
2. Apaga uma nota.

## TECNOLOGIAS

**Linguagem:** Kotlin 2.2.10

**Interface:** Jetpack Compose (Compose BOM 2026.02.01), Material 3

**Rede:** Retrofit 3.0.0 + kotlinx-serialization-json 1.9.0

**Imagens:** Coil 3.4.0

**Persistência:** Room 2.8.5 (com KSP 2.3.4) para favoritos e notas; SharedPreferences para o idioma escolhido

**Tradução:** ML Kit Translate 17.0.3 (no dispositivo, inglês → português)

**Arquitetura de estado:** ViewModel + Lifecycle 2.11.0, com estados de interface modelados como `sealed interface`

**Ferramentas de build:** Android Gradle Plugin 9.5.0

**SDK:** minSdk 26, compileSdk 37

**API:** `https://science.nasa.gov/wp-json/wp/v2/apod-basic` (não requer chave de API).

## ESTRUTURA DO CÓDIGO

| Pasta / ficheiro | Conteúdo | Responsabilidade |
|---|---|---|
| `data/remote/` | `ApodApi`, `ApodClient` | Chamadas à API da NASA |
| `data/model/` | `ApodItem` | Dados que chegam da API |
| `data/local/` | `FavoriteApod`, `FavoriteDao`, `AppDatabase`, `FavoriteMapper` | Base de dados local (Room) |
| `data/translation/` | `ExplanationTranslator` | Tradução no dispositivo (ML Kit) |
| `data/settings/` | `AppLanguage`, `SettingsRepository` | Idioma escolhido, guardado em `SharedPreferences` |
| `ui/today/` | `TodayScreen`, `TodayViewModel`, `TodayUiState` | Ecrã Hoje |
| `ui/archive/` | `ArchiveScreen`, `ArchiveViewModel`, `ArchiveUiState` | Ecrã Arquivo |
| `ui/favorites/` | `FavoritesScreen`, `FavoriteDetailScreen`, `FavoritesViewModel` | Lista de favoritos e detalhe |
| `ui/translation/` | `TranslationViewModel` | Pedidos de tradução e cache em memória |
| `ui/settings/` | `SettingsViewModel` | Estado do idioma escolhido |
| `ui/navigation/` | `AppTab` | Separadores da barra de navegação |
| `ui/components/` | `StatusStates`, `TranslatableText` | Componentes reutilizáveis (carregamento, mensagem, texto traduzível) |
| `ui/theme/` | `Color`, `Theme`, `Type` | Cores, tema e tipografia |
| `util/` | `ApodDate`, `HtmlText` | Funções auxiliares |
| `ui/StardustApp.kt` | | `Scaffold`, barra de topo com menu de idioma, barra de navegação e escolha do ecrã |
| `MainActivity.kt` | | Ponto de entrada da aplicação |
 

## DECISÕES E DESENHOS PRINCIPAIS

**TEMA ESCURO FIXO E TÍTULOS COM FONTE COM SERIFA**
A cor dinâmica ('dynamicColor') foi desligada porque, se estivesse ligada, o Android copiaria as cores do papel de parede do utilizador e ignoraria a paleta da aplicação. A paleta própria foi definida com fundo escuro como o espaço e dourado como as estrelas. A fonte com serifa foi escolhida porque dá um ar clássico e editorial, além de  remeter aos atlas astronômicos.

**'FavoriteApod' SEPARADO DE 'ApodItem'**
ApodItem representa os dados recebidos da NASA e FavoriteApod representa o que é guardado no dispositivo. Mantê-los separados significa que uma alteração na API da NASA não obriga a mexer na base de dados, e vice-versa. Uma função de conversão (toFavorite()) passa os dados de um para o outro, e o FavoriteApod acrescenta a nota pessoal e a data em que o registo foi guardado.

**NAVEGAÇÃO POR ESTADO SIMPLES, SEM NAVIGATION COMPOSE**
São três separadores e um ecrã de detalhe, duas variáveis de estado em StardustApp bastaram (o separador selecionado e a data do favorito aberto). Esse estado fica no componente pai e é passado aos filhos (state hoisting), o que permite, por exemplo, reabrir a lista ao tocar de novo no separador Favoritos.

## COMO INSTALAR E EXECUTAR

**INSTALAÇÃO RÁPIDA (APK)**
Descarregue o APK de depuração em (https://github.com/brunamichelecr/Stardust/releases/download/App/Stardust.apk) e abra-o num telemóvel Android 8.0 ou superior. Se o Android pedir, permita a instalação de aplicações de fontes desconhecidas.

**COMPILAR A PARTIR DO CÓDIGO**
1. Abrir a pasta do projeto no Android Studio.
2. Aguardar a sincronização do Gradle.
3. Escolher um emulador ou ligar um telemóvel.
4. Carregar em Run.

## ALTERAÇÃO EM RELAÇÃO AO RELATÓRIO INICIAL

**iOS x Android** - O relatório inicial previa iOS/SwiftUI. Porém o projeto foi desenvolvido em Android (Kotlin + Jetpack Compose), por falta de equipamento compatível com iOS. A alteração foi autorizada pelo docente.

**API** - O endpoint utilizado não exige chave API, portanto não foi necessária autenticação com chave de API individual.

**EXCLUSÃO** - Apagar favoritos deslizando foi trocado por ícone de lixeira em cada cartão de favorito.

**FAVORITOS** - Filtro de favoritos por categoria foi substituído por pesquisa por título do registro.

## LIMITAÇÕES

**NOTA NÃO GUARDADA** - Se o utilizador sair do detalhe sem guardar, o texto escrito na nota não é salvo.

**PESQUISA** - Limitada ao título dos favoritos.

**TRADUÇÃO** só inglês→português. Na primeira utilização é preciso internet para descarregar o pacote de idioma (cerca de 30 MB). As traduções ficam apenas em memória e são refeitas quando a aplicação é aberta de novo. Como é tradução automática, termos científicos podem ficar imprecisos.

**TESTES** - Todos os testes foram realizados manualmente e em telemóvel. Não existem testes automatizados.

**Android 12 OU SUPERIOR** - A cor de fundo do ecrã de abertura do sistema não foi verificada em todos os aparelhos.

**VÍDEOS** - Quando o registro do dia é um vídeo, é exibido um botão para abri-lo direto no site da NASA. Não foi feito um reprodutor próprio.

## TRABALHOS FUTUROS

Funcionalidades que foram cogitadas mas ainda não foram implementadas

**BOTÃO PARTILHAR** - Botão que permite partilhar determinado conteúdo por Whatsapp.

**BOTÃO EXPLIQUE-ME** - Botão que pede a um LLM uma explicação simplificada do texto da imagem. 

**NOTIFICAÇÃO** - Notificar o usuário quando uma nova imagem estiver disponível.

## CRÉDITOS
 
Imagens e textos: NASA APOD (https://apod.nasa.gov). Os direitos de cada imagem pertencem aos respetivos autores. A aplicação apresenta o crédito e o copyright indicados pela API nos ecrãs Hoje e Arquivo.




















