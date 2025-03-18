# **TG2 - Modelagem de negócio e prototipação**

## **PrimeFlix**

### **🔍 1. Base de Referência**

📌 Utilizamos um modelo extraído de uma prova antiga sobre um serviço de streaming como base para estruturar o núcleo do sistema. Esse modelo inicial já continha entidades fundamentais como "Conta", "Usuário", "Streaming", "Filme", "Série", "Temporada" e "Episódio". Além disso, apresentava algumas relações básicas entre essas entidades, definindo como elas interagem dentro do sistema.

![image](https://github.com/user-attachments/assets/a3394502-8849-4684-9e1d-9f46900942fc)

### **🚀 2. Expansão Baseada em Casos de Uso**

Após definir o core do sistema, expandimos a modelagem com base nos casos de uso identificados para os diferentes atores envolvidos no negócio. Utilizamos os seguintes papéis para definir novas entidades e relações:

- **👥 Usuários:** Têm a capacidade de consumir conteúdo, avaliar o material, gerenciar contas e planos.
- **🎬 Clientes (Produtores):** Podem licenciar conteúdo, criar material, monitorar performance e produzir filmes.
- **📢 Anunciantes:** São responsáveis por comprar anúncios, criar campanhas e monitorar a performance de suas ações publicitárias.


![image](https://github.com/user-attachments/assets/2afbabd2-eb61-4eb0-9f2d-1926aef9e681)


### **🔧 3. Adaptação e Modificações**

Com base nesses casos de uso, realizamos as seguintes modificações no modelo original:

- ✅ Inclusão da entidade "PrimeFlix" (ou equivalente) como plataforma de Streaming, representando a empresa que oferece os serviços aos usuários.
- ✅ Criação da entidade "Anunciante" e "Gerenciador", permitindo a modelagem de campanhas publicitárias e o monitoramento de performance.
- ✅ Definição da entidade "Cliente (Produtor)", representando empresas que produzem conteúdo para a plataforma.
- ✅ Adaptação das relações entre os elementos, garantindo que o fluxo de informações entre produtores, anunciantes e usuários esteja devidamente representado.

Dessa forma, conseguimos construir um modelo mais completo, que atende tanto às necessidades técnicas quanto aos requisitos de negócio, garantindo uma visão clara das interações dentro da plataforma de streaming. 🎥🎞️

![image](https://github.com/user-attachments/assets/0ff68f37-fb35-471c-ac84-974485639346)

