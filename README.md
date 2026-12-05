# Minha Biblioteca — App (frontend)

Aplicativo mobile em **React Native (Expo)** para organizar seus livros: cadastre o que quer ler, está lendo ou já leu, dê uma nota e faça anotações.
O app consome a API do repositório **biblioteca-api** (Node.js + Express + Mongoose) e implementa um **CRUD completo**:

| Operação | Como fazer no app |
|---|---|
| **Create** | Botão **+ Novo livro** → preencher o formulário → *Cadastrar livro* |
| **Read** | Tela inicial lista os livros (filtros por status e *pull-to-refresh*) |
| **Update** | Tocar em um livro → alterar os dados → *Salvar alterações* |
| **Delete** | Ícone da lixeira no card → confirmar |

Todos os dados ficam salvos no backend (MongoDB).

## Requisitos
- [Node.js](https://nodejs.org) 18 ou superior
- App **Expo Go** no celular (Android/iOS) **ou** um emulador
- A API (repositório `biblioteca-api`) rodando

## Como rodar
1. **Suba o backend** seguindo o README do repositório `biblioteca-api` (`npm run dev`).
2. Neste projeto, instale as dependências:
   ```bash
   npm install
   npx expo install --fix     # alinha as versões com o seu Expo Go
   ```
3. Configure o endereço da API:
   ```bash
   cp .env.example .env       # no Windows (cmd): copy .env.example .env
   ```
   Edite o `.env` e ajuste `EXPO_PUBLIC_API_URL`:

   | Onde o app roda | Valor |
   |---|---|
   | Celular físico (Expo Go) | `http://IP-DO-SEU-PC:3000` (ex.: `http://192.168.0.10:3000`) |
   | Emulador Android | `http://10.0.2.2:3000` |
   | Emulador iOS / navegador | `http://localhost:3000` |

   > Para descobrir o IP do computador: `ipconfig` (Windows) ou `ifconfig` / `ip a` (Linux/macOS).
   > O celular e o computador precisam estar na **mesma rede Wi-Fi**.
4. Inicie o app:
   ```bash
   npx expo start
   ```
   Escaneie o QR code com o Expo Go (ou pressione `a` para o emulador Android, `w` para o navegador).

Se você mudar o `.env`, reinicie com `npx expo start -c`.

## Problemas comuns
- **"Não foi possível conectar à API"**: confira se o backend está rodando, se o IP no `.env` está correto e se o firewall libera a porta 3000.
- **Tela em branco depois de mudar o .env**: rode `npx expo start -c` para limpar o cache.

## Estrutura
```
App.js                  # navegação (Stack: Lista → Form)
src/
  api.js                # chamadas HTTP à API (fetch)
  theme.js              # cores e status
  components/           # LivroCard, Estrelas
  screens/              # ListaScreen, FormScreen
```
