# Flash Filmes — Android

Projeto inicial Android nativo em Kotlin + Jetpack Compose.

## Abrir no Android Studio
1. Instale o Android Studio (versão recente) e o Android SDK 35.
2. Extraia a pasta `FlashFilmesAndroid`.
3. No Android Studio, escolha **Open** e selecione essa pasta.
4. Aguarde a sincronização do Gradle.
5. Conecte um celular Android com depuração USB ou use um emulador.
6. Clique em **Run**.

## Conectar o TMDB
1. Crie uma conta em https://www.themoviedb.org/signup
2. Solicite uma chave de API em https://www.themoviedb.org/settings/api
3. Abra o app e cole a chave na janela **Conectar ao TMDB**.

A chave é guardada nas preferências locais do app. Para uma publicação comercial ou distribuição ampla, não exponha uma chave privada em um aplicativo cliente: implemente um backend/proxy e revise os termos de uso do TMDB.

## Gerar APK
No Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
O APK de depuração costuma ser criado em `app/build/outputs/apk/debug/app-debug.apk`.

## O que está incluído
- Interface escura azul-marinho com destaque azul.
- Navegação Início, Busca, Filmes, Séries e Minha Lista.
- Integração inicial com endpoints populares, tendências e busca do TMDB.
- Detalhes básicos, pôsteres, sinopses, notas e ano.
- Lista Quero assistir / Já assisti, persistida localmente.
- Nenhuma reprodução de filmes ou séries.

## Próximas etapas recomendadas
- Implementar busca com debounce e filtros/ordenação por gênero.
- Consultar detalhes completos, elenco, direção, duração, trailers e provedores regionais.
- Completar avaliações pessoais e anotações persistentes por título.
- Adicionar backend seguro para API, política de privacidade e assinatura do app.
- Testes em aparelhos reais, acessibilidade e otimização antes de publicar.

## Crédito TMDB
Este produto usa a API do TMDB, mas não é endossado nem certificado pelo TMDB.
