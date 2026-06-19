# 🎓 Study Planner Pro

O **Study Planner Pro** é uma aplicação web interativa e de alta usabilidade projetada para o gerenciamento dinâmico de rotinas de estudo. O projeto simula a lógica de um dashboard de produtividade, integrando cálculo de métricas em tempo real e alternância inteligente de interface visual.

---

## 🚀 Principais Funcionalidades

* **Gerenciamento CRUD Completo:** Inclusão instantânea de tarefas, alteração de status (concluído/pendente) e exclusão.
* **Persistência de Dados em Duas Camadas:** Utilização do `LocalStorage` do navegador para manter salvas tanto a lista de atividades quanto a preferência de tema do usuário.
* **Cálculo de Métricas Dinâmicas:** Dashboard reativo que calcula o total de registros, itens concluídos e a taxa percentual de progresso.
* **Barra de Progresso Fluida:** Indicador visual que se expande de forma suave conforme os objetivos do estudante são atingidos.
* **Engine de Tema Dual (Dark/Light):** Transição de cores otimizada para o conforto visual em longas sessões de estudo noturno.

---

## 🛠️ Arquitetura Técnica e Engenharia do Código

A aplicação foi estruturada focando na separação de responsabilidades utilizando apenas tecnologias web nativas (**Vanilla Architecture**):

### 🪐 HTML5 (Estrutura Semântica)
* Implementação de elementos limpos utilizando ícones vetoriais via CDN do **Font Awesome 6**.
* Layout acessível e adaptado para leitores de tela estruturado em cartões dinâmicos.

### 🎨 CSS3 (Interface e Variáveis Globais)
* **CSS Custom Properties (Variáveis):** Gerenciamento centralizado do ecossistema de cores através das pseudo-classes `:root` e `.dark`.
* **Design Responsivo:** Utilização de **CSS Grid** e **Flexbox** aliados a `@media queries` para garantir que o planner funcione perfeitamente de telas móveis de 320px até monitores Desktop de alta resolução.
* **Transições Fluídas:** Manipulação da propriedade `transition` no corpo da página para suavizar a troca do tema escuro.

### ⚡ JavaScript ES6+ (Lógica de Estado e Reatividade)
* **State Management (Gerenciamento de Estado):** A aplicação gerencia uma lista global de objetos `tasks` onde cada item possui propriedades únicas (`id`, `text`, `completed`).
* **Tratamento de Dados Imutáveis:** Uso de métodos de array modernos como `.map()` para atualizar estados de conclusão e `.filter()` para remoção segura de elementos sem mutar dados diretamente por índice.
* **Renderização Dinâmica do DOM:** Manipulação eficiente do elemento `innerHTML` gerando templates string baseados em dados reais e tratamento de cenários de lista vazia (Empty State).
* **Captura de Eventos Avançada:** Escuta ativa via `addEventListener` para permitir a inserção de tarefas pressionando a tecla `Enter`.

---

## 💻 Visualização Prática

Se o projeto estiver hospedado no GitHub Pages ou em plataformas similares, você pode testá-lo diretamente pelo link abaixo:

> 🔗 **[Clique aqui para acessar o Study Planner Pro](SUA_URL_DO_GITHUB_PAGES_OU_VERCEL)**

---

## 📦 Como Clonar e Executar o Projeto

Como o software não possui dependências externas ou servidores de compilação pesados, a inicialização local leva menos de um minuto:

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/Eduardo227hash/Planner-de-Estudos
   ```

2. **Entre no diretório do projeto:**
   ```bash
   cd Planner_de_Estudos
   ```

3. **Inicie a execução:**
   Basta clicar duas vezes sobre o arquivo `index.html` ou utilizar a extensão **Live Server** diretamente do seu VS Code para habilitar o recarregamento automático durante o desenvolvimento.

---

## 👤 Autor

Desenvolvido com foco em boas práticas de programação por **Eduardo Cavalcante Marques Santos**.

* GitHub: [@SEU_USUARIO](https://github.com/Eduardo227hash)
