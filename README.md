## Descrição

Aplicativo de lista de compras desenvolvido em React Native com TypeScript. O app permite adicionar itens com categoria, marcar como comprado, excluir itens e limpar toda a lista. Os dados ficam salvos localmente com AsyncStorage, mesmo fechando o app os itens continuam salvos.

## Funcionalidades

- Adicionar itens à lista
- Escolher categoria do item (Geral, Fruta, Limpeza, Bebida, Laticinios, Outro)
- Marcar item como comprado
- Excluir item da lista
- Limpar toda a lista
- Contador de itens: total, pendentes e comprados

## Como executar

- Node.js instalado
- Expo CLI instalado
- App Expo Go no celular ou web no navegador

## Passos

Clonar o repositório
=
git clone https://github.com/seu-usuario/lista-de-compras.git

Entrar na pasta
=
cd lista-de-compras

Instalar dependências
npm install

Instalar AsyncStorage
npx expo install @react-native-async-storage/async-storage

Rodar o projeto
npx expo start ou npm start funcionam


Depois é só escanear o QR Code com o Expo Go no celular e ser feliz.
