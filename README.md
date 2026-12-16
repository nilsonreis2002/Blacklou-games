# Partitura Interativa

Plataforma web responsiva para aprender música, tocar instrumentos e criar composições.

## O que já está no repositório
- Interface responsiva com navegação adaptada para desktop e celular.
- Identidade visual com logo horizontal para computador, logo vertical para celular e favicon.
- Instrumentos virtuais via SoundFont carregados sob demanda (dependem de conexão no primeiro carregamento).
- Exercícios iniciais de teoria musical.
- Editor de notas e exportação MIDI.
- Laboratório básico de batidas eletrônicas.
- Importação inicial de MusicXML e reprodução de sequência.
- Plano de estudo guiado.
- Páginas institucionais: Sobre, Contato, Privacidade e Termos.
- Código de verificação AdSense e arquivo ads.txt com o publisher cadastrado.
- robots.txt, metadados básicos e atualização do cache PWA.

## Limitações funcionais conhecidas — próximas entregas
1. Instrumentos: trocar/expandir os timbres para bibliotecas de samples licenciadas e melhorar latência/expressividade.
2. Estúdio: implementar mixer multipista real, gravação, automação, efeitos DSP e exportação de áudio.
3. Leitor musical: implementar OMR para PDF/imagens, leitura de tablaturas e renderização de partitura; hoje a leitura estruturada é inicial via MusicXML.
4. Professor IA: integrar modelo por backend seguro, com autenticação, limites de uso e proteção de chaves.
5. Contas e projetos: criar backend para cadastro, sincronização, salvar e compartilhar composições. Atualmente a exportação MIDI é local.
6. Otimização e QA: testar em aparelhos reais, acessibilidade, performance, navegadores e tamanhos de tela; a interface já possui layout responsivo, mas precisa de testes completos.

## AdSense e publicação
- O código de verificação usa o publisher ID fornecido pelo proprietário e o ads.txt está na raiz.
- O domínio público ainda precisa ser configurado/confirmado para criar um sitemap absoluto e verificar a publicação.
- A inserção do código não significa aprovação. O proprietário deve adicionar o domínio no painel do AdSense, verificar o site e solicitar análise.
- Não inserir anúncios próximos de controles de instrumentos, botões de reprodução, navegação ou áreas de interação.
- Revisar a política de privacidade e configurar uma CMP/consentimento conforme as regiões e regras aplicáveis antes de ativar publicidade personalizada.

## Executar
Sirva os arquivos por HTTPS em um host estático (Cloudflare Pages, GitHub Pages ou equivalente). O Service Worker exige contexto seguro.

## Tecnologias
HTML, CSS, JavaScript, Web Audio API, SoundFont Player e MusicXML.
