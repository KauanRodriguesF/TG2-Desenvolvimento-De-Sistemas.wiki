## **PrimeFlix 🚀**

Modelo de Domínio

### **1. Base de Referência**

📌 Utilizamos um modelo extraído de uma prova antiga sobre um serviço de streaming como base para estruturar o núcleo do sistema. Esse modelo inicial já continha entidades fundamentais como "Conta", "Usuário", "Streaming", "Filme", "Série", "Temporada" e "Episódio". Além disso, apresentava algumas relações básicas entre essas entidades, definindo como elas interagem dentro do sistema.

![image](https://github.com/user-attachments/assets/a3394502-8849-4684-9e1d-9f46900942fc)

### **2. Expansão Baseada em Casos de Uso**

Após definir o core do sistema, expandimos a modelagem com base nos casos de uso identificados para os diferentes atores envolvidos no negócio. Utilizamos os seguintes papéis para definir novas entidades e relações:

- **👥 Usuários:** Têm a capacidade de consumir conteúdo, avaliar o material, gerenciar contas e planos.
- **🎬 Clientes (Produtores):** Podem licenciar conteúdo, criar material, monitorar performance e produzir filmes.
- **📢 Anunciantes:** São responsáveis por comprar anúncios, criar campanhas e monitorar a performance de suas ações publicitárias.


![image](https://github.com/user-attachments/assets/2afbabd2-eb61-4eb0-9f2d-1926aef9e681)


### **3. Adaptação e Modificações**

Com base nesses casos de uso, realizamos as seguintes modificações no modelo original:

- ✅ Inclusão da entidade "PrimeFlix" (ou equivalente) como plataforma de Streaming, representando a empresa que oferece os serviços aos usuários.
- ✅ Criação da entidade "Anunciante" e "Gerenciador", permitindo a modelagem de campanhas publicitárias e o monitoramento de performance.
- ✅ Definição da entidade "Cliente (Produtor)", representando empresas que produzem conteúdo para a plataforma.
- ✅ Adaptação das relações entre os elementos, garantindo que o fluxo de informações entre produtores, anunciantes e usuários esteja devidamente representado.

Dessa forma, conseguimos construir um modelo mais completo, que atende tanto às necessidades técnicas quanto aos requisitos de negócio, garantindo uma visão clara das interações dentro da plataforma de streaming. 🎥🎞️

![image](https://github.com/user-attachments/assets/0ff68f37-fb35-471c-ac84-974485639346)

Prototipação

![image](https://github.com/user-attachments/assets/df767e54-ce4f-46d2-b80f-8b3fff2609df)

# Página de Login - PrimeFlix

## Objetivo Geral
A página de login foi projetada para permitir que os usuários acessem suas contas de forma **segura** e **eficiente**, oferecendo opções claras para novos usuários e clientes. A interface é limpa e focada na usabilidade, priorizando a experiência do usuário.

---

## Principais Elementos e Objetivos

### 1. Campo de Email
- **Objetivo**: Permitir que o usuário insira seu endereço de email cadastrado.
- **Descrição**: Campo de texto com placeholder "Email" para guiar o usuário.

### 2. Campo de Senha
- **Objetivo**: Solicitar a senha do usuário para autenticação.
- **Descrição**: Campo de texto seguro (com ocultação de caracteres).

### 3. Botão "Entrar"
- **Objetivo**: Confirmar as credenciais e redirecionar para a página inicial.
- **Descrição**: Botão de ação primária, destacado visualmente.

### 4. Link "Primeira vez? Cadastre-se"
- **Objetivo**: Direcionar novos usuários para a página de cadastro.
- **Descrição**: Texto clicável com destaque visual.

### 5. Link "Clique aqui se for cliente"
- **Objetivo**: Oferecer acesso diferenciado para clientes (produtores/anunciantes).
- **Descrição**: Texto clicável que redireciona para uma área específica.

### 6. Texto "Esqueci a senha"
- **Objetivo**: Indicar uma futura funcionalidade de recuperação de senha.
- **Descrição**: Texto simples, sem funcionalidade ativa nesta versão.

---

## Considerações Finais
A página de login foi projetada para ser **intuitiva** e **segura**, garantindo que os usuários possam acessar suas contas com facilidade. Além disso, oferece caminhos claros para novos usuários e clientes, como produtores e anunciantes.
