# Gerenciador de Tarefas ✅

## 📌 Descrição  
Este projeto é um **Gerenciador de Tarefas** desenvolvido em **React**, utilizando **Tailwind CSS** para estilização e **React Router** para navegação entre páginas.  
O objetivo é permitir ao usuário **adicionar, visualizar, marcar como concluídas e remover tarefas** de forma simples e intuitiva.

---

## 🚀 Funcionalidades  
- **Adicionar Tarefa**: Criar novas tarefas com título e descrição.  
- **Listar Tarefas**: Exibir todas as tarefas cadastradas.  
- **Marcar como Concluída**: Marcar/desmarcar uma tarefa como concluída ao clicar sobre ela.  
- **Remover Tarefa**: Excluir uma tarefa da lista.  
- **Visualizar Detalhes**: Acessar uma página de detalhes da tarefa selecionada.  
- **Navegação entre páginas**: Utiliza React Router para alternar entre a lista de tarefas e a página de detalhes.  

---

## 🛠️ Estrutura de Arquivos  
- **App.jsx** → Componente principal, gerencia o estado das tarefas e integra os componentes de adicionar e listar tarefas.  
- **AddTask.jsx** → Formulário para adicionar novas tarefas.  
- **Tasks.jsx** → Lista de tarefas, com opções de concluir ou remover.  
- **TaskPage.jsx** → Página de detalhes da tarefa (via React Router).  
- **main.jsx** → Configuração do React Router e renderização do App.  
- **index.css** → Importa o Tailwind CSS.  

---

## 🧩 Tecnologias Utilizadas  
- [React](https://react.dev/)  
- [Tailwind CSS](https://tailwindcss.com/)  
- [React Router DOM](https://reactrouter.com/)  
- [Lucide React](https://lucide.dev/) (ícones)  

⚠️ O projeto utiliza **Tailwind CSS**, então é necessário garantir que o **PostCSS** e o arquivo de configuração do Tailwind estejam corretamente configurados.  

---

## ⚙️ Instalação e Execução  

1. **Clone o repositório**  
   ```bash
   git clone <url-do-repositorio>
   cd <nome-da-pasta>
