# VoicePass — Expo React Native v2

Aplicação de demonstração para carteira partilhada de minutos, com tema claro/escuro, navegação por separadores e dados locais persistidos.

## Equipa
- Emilio Damiao — Engenharia de Redes (responsável pela pasta `src/network/`)
- Daniel Zola — Programação
- Antonio Luzolo — Design
- ITEL — 11.ª classe

## Tecnologias
- Expo SDK 53 + React Native + TypeScript
- Expo Router
- NativeWind (Tailwind CSS para React Native)
- lucide-react-native
- Zustand + AsyncStorage
- Componentes próprios inspirados no padrão visual shadcn/ui

> Nota: shadcn/ui é direcionado à web. Para React Native, este projeto usa componentes locais com API e estética inspiradas no shadcn, sem importar componentes web incompatíveis.

## Executar
```bash
npm install
npx expo start
```
Para Android: `npm run android`. Para iOS: `npm run ios`.

## O que funciona nesta versão
- Tema claro/escuro/sistema e persistência da preferência.
- Dashboard com saldo e ações.
- Pedir minutos, aprovar/rejeitar pedidos e partilhar com limite.
- Histórico, notificações, perfil e definições.
- Dados de demonstração persistidos localmente no dispositivo.

## Limites importantes
- Os minutos são créditos virtuais de demonstração, não minutos reais da operadora.
- Não há ainda servidor, autenticação remota, VoIP ou integração com operadoras.
- A deteção de SIM e chamadas de operadora depende de APIs nativas e permissões específicas; não é simulada como funcionalidade real.

## Ecrãs incluídos
Dashboard, carteira, atividade/autorização, pedir minutos, partilhar minutos, cartões SIM, chamadas, notificações, perfil, definições, sobre e créditos.

## Organização da rede
Emilio deve trabalhar em `src/network/`. Os ficheiros dessa pasta contêm apenas comentários e contratos TODO, sem lógica de rede implementada. A integração deve usar HTTPS, autenticação forte, validação no servidor, idempotência e transações atómicas para reservas e débitos.


## Tradução e bibliotecas visuais
- LibreTranslate: tradução dinâmica via `src/i18n/translate.ts` (uma chamada por texto, com cache local).
- Configura `EXPO_PUBLIC_TRANSLATE_API_URL` e, se necessário, `EXPO_PUBLIC_TRANSLATE_API_KEY` a partir de `.env.example`.
- O endpoint público pode ter limites, indisponibilidade ou exigir chave. Para produção, usar instância própria/proxy backend; não expor chave privada no bundle Expo.
- Idioma selecionável em Perfil > Idioma. A primeira versão traduz o conjunto de textos registado na lista `UI_TEXTS`; acrescentar novas strings a essa lista ou integrá-las com `useT()` para cobrir novos ecrãs.
- UI: NativeWind, lucide-react-native, expo-linear-gradient e expo-haptics; componentes locais inspirados no shadcn/ui.


## Protótipo interativo — fluxo de demonstração
1. Início mostra saldo, UUID local e pedidos pendentes.
2. Pedir minutos permite escolher um dos membros de demonstração ou escrever o UUID.
3. Atividade permite aprovar/rejeitar pedidos; ao aprovar, debita saldo local e cria histórico.
4. Carteira permite definir o limite e testar créditos.
5. Partilhar minutos faz validação de destinatário, saldo e limite e regista o débito local.
6. Perfil permite tema e idioma.
Os membros VP-EMI-2026, VP-DAN-2026 e VP-ANT-2026 são identidades fictícias de teste. Não representam contas reais nem conectividade entre aparelhos.

## Compatibilidade e chamadas (v2.1.0)

- React 19 continua alinhado com Expo SDK 53 / React Native 0.79.
- `lucide-react-native` fica fixado em `0.511.0`, versão que inclui suporte a React 19; `react-native-svg` fica fixado em `15.11.2`, peer necessário para renderizar os ícones. Se o npm continuar a indicar `0.468.0`, apaga `node_modules` e `package-lock.json` antigos e volta a instalar com o `package.json` desta versão.
- Ecrãs usam áreas seguras, largura máxima de conteúdo e espaçamentos adaptáveis a ecrãs pequenos, tablets e orientações horizontal/vertical.
- O ecrã Chamadas inclui teclado numérico, edição do número e contactos demonstrativos. O botão de chamada abre o marcador nativo do telefone (`tel:`); a chamada é feita pela operadora e não fica dentro do VoicePass.
- Chamadas VoIP reais dentro da aplicação ainda exigem backend de sinalização, WebRTC/serviço de áudio, autenticação e permissões de microfone. Não estão ativadas nesta versão.

### Instalação limpa no Windows

No PowerShell, dentro da pasta do projeto:

```powershell
Remove-Item -Recurse -Force node_modules -ErrorAction SilentlyContinue
Remove-Item package-lock.json -ErrorAction SilentlyContinue
npm install
npx expo install --check
npx expo start -c
```

Não uses `--force` nem `--legacy-peer-deps` para esconder conflitos de versões.
"# VoicePass" 
