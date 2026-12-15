# Barber Shop

App Android em Kotlin para agendar horário numa barbearia: o cliente cria a conta, vê os serviços e escolhe data, hora e barbeiro. O agendamento é salvo no Cloud Firestore.

![Demonstração do app](barbearia.gif)

## Funcionalidades

- Cadastro e login com e-mail e senha (Firebase Authentication), com validação dos campos
- Tela inicial com os serviços em grade (RecyclerView com adapter próprio)
- Agendamento com seletor de data, seletor de hora (24 h) e escolha entre três barbeiros
- Mensagens de validação e de sucesso com Snackbar
- Gravação do agendamento no Firestore (coleção `agendamento`)

## Tecnologias

- Kotlin
- Android SDK (mínimo 24, alvo 33)
- View Binding
- RecyclerView com GridLayoutManager
- Firebase Authentication e Cloud Firestore (via Firebase BoM); o Realtime Database está configurado, mas não é usado
- Material Components

## Telas

| Tela | Função |
|---|---|
| `MainActivity` | Login |
| `view/Cadastro` | Criação de conta |
| `view/Home` | Boas-vindas e lista de serviços |
| `view/Agendamento` | Escolha de data, hora e barbeiro |

## Como rodar

1. Clone o repositório e abra a pasta no Android Studio.
2. Crie um projeto no [Firebase](https://console.firebase.google.com/), ative o login por **E-mail/senha** e o **Cloud Firestore**, e registre um app Android com o pacote `com.danrley.barbershop`.
3. Baixe o `google-services.json` do seu projeto e coloque em `app/` (o arquivo não vai para o repositório: está no `.gitignore`).
4. Rode em um emulador ou celular.

## Estrutura

```
app/src/main/java/com/danrley/barbershop/
├── MainActivity.kt      # login
├── adapter/             # ServicosAdapter
├── model/               # Servicos
└── view/                # Cadastro, Home, Agendamento
```

## Próximos passos

- Validar o horário de funcionamento (hoje a checagem não bloqueia horários fora de 08:00–19:00)
- Permitir mais de um agendamento por cliente (hoje o documento usa o e-mail do cliente como ID e é sobrescrito)
- Mostrar sucesso só depois de confirmar a gravação (hoje a mensagem aparece mesmo se a gravação falhar)
- Listar e cancelar agendamentos
