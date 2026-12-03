# 🛒 Comprar: lista de compras

App mobile de lista de compras feito em **React Native + Expo** com **TypeScript**. Você adiciona itens, filtra por status (pendente / comprado) e a lista continua salva mesmo depois de fechar o app.

## Funcionalidades

- Adicionar itens à lista
- Filtrar a lista por status (**pendente** / **comprado**)
- Remover itens
- Persistência local com **AsyncStorage**, sem precisar de back-end

**Em andamento:** alternar o status do item com um toque e limpar a lista inteira.

## Tecnologias

- React Native + Expo
- TypeScript
- AsyncStorage
- Lucide Icons (`lucide-react-native`)

## Destaques técnicos

- **Camada de storage isolada** (`src/storage/itemsStorage.ts`): as telas não falam direto com o AsyncStorage, o que facilita trocar por uma API no futuro
- **Componentes reutilizáveis** (`Button`, `Input`, `Filter`, `Item`, `StatusIcon`), cada um com seu próprio arquivo de estilos
- Status tipado com `enum` (`FilterStatus`)

## Estrutura

```
src/
├── app/Home/        # Tela principal
├── components/      # Button, Input, Filter, Item, StatusIcon
├── storage/         # Persistência (AsyncStorage)
└── types/           # Tipagens
```

## Como rodar

```bash
npm install
npx expo start
```

Escaneie o QR code com o **Expo Go** ou rode em um emulador Android/iOS.

## Licença

MIT
