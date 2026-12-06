# Biometria: controle de acesso por reconhecimento facial

Sistema web de autenticação por **biometria facial** com **níveis de acesso**. O usuário é cadastrado com uma foto do rosto e, para entrar, passa por uma validação facial; o nível de acesso dele define qual conteúdo pode ver.

Projeto acadêmico da APS do 6º semestre de Ciência da Computação (UNIP).

| Tela inicial | Código de segurança para cadastro |
|---|---|
| ![Tela inicial com os três níveis de acesso](docs/img/inicio.png) | ![Janela pedindo o código de segurança](docs/img/codigo-seguranca.png) |

## Como funciona

1. **Cadastro:** depois de informar um código de segurança, o usuário envia nome, e-mail, telefone, nível de acesso (1 a 3) e uma foto.
2. **Processamento da imagem:** a API converte a foto para tons de cinza, equaliza o histograma e detecta o rosto com Haar Cascade (OpenCV). Fotos sem rosto ou com mais de um rosto são recusadas.
3. **Treinamento:** o rosto recortado atualiza um modelo **LBPH** (Local Binary Patterns Histograms), usando o ID do usuário como rótulo.
4. **Login:** a API reconhece o rosto, busca o usuário no MySQL, confere se o nível dele permite o acesso pedido e devolve um token **JWT** com o conteúdo daquele nível.

## Tecnologias

- **Backend:** Python, Flask, OpenCV (LBPH), PyJWT, MySQL
- **Frontend:** Angular 20, Angular Material, MediaPipe (detecção de rosto na câmera)
- **Infra:** Docker Compose (banco, API e frontend)

## Como executar

Requisitos: Docker com Docker Compose.

1. Copie `.env.example` para `.env` e defina `CODIGO_SEGURANCA` e `JWT_SECRET_KEY`.
2. Suba os serviços:

   ```bash
   docker compose up
   ```

3. Acesse o frontend em http://localhost:4200 (a API fica em http://localhost:5000).

O banco precisa de uma tabela `users` com as colunas `id`, `nome`, `email`, `telefone`, `nivel_acesso` e `biometria_facial`.

## Estrutura

```
api/        # API Flask: rotas, serviços de biometria, autenticação e usuários
frontend/   # Aplicação Angular
compose.yaml        # ambiente de desenvolvimento
compose.prod.yaml   # build de produção
.env.example        # modelo das variáveis secretas
```

## Privacidade

O modelo treinado (`api/src/models/lbph_model.yml`) é gerado quando alguém se cadastra e contém dados biométricos derivados dos rostos. Por isso ele **não é versionado** (está no `.gitignore`).
