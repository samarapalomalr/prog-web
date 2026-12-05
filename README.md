# Programação Web 

**Instituição:** Universidade Federal de Ouro Preto (UFOP)  
**Curso:** Ciência da Computação  
**Disciplina:** Programação Web  
**Professora:** Aline  
**Aluna:** Samara Paloma Lopes Augusto Ribeiro  

Repositório destinado ao armazenamento das atividades, roteiros práticos e projetos desenvolvidos ao longo da disciplina.

---

## Ementa
- Introdução à Internet, World Wide Web e sociedade da informação.
- Aplicações Web: evolução e arquitetura.
- Linguagens de marcação (HTML/HTML5, XML) e folhas de estilos (CSS).
- Programação do lado do cliente (Tailwind CSS, frontend).
- Abordagens e tecnologias do lado do servidor (Python & Framework Django - MTV).
- Padrões de projeto, requisitos de qualidade (usabilidade, desempenho, acessibilidade) e serviços Web.

---

## 📍 Roteiros Práticos

### Backend (Django)
- [x] **Roteiro 05:** Introdução ao Django (Projeto Inicial)
- [x] **Roteiro 06:** Criando modelos e rotas com Django
- [x] **Roteiro 07:** Criando modelos e relacionamento com Django
- [x] **Roteiro 08:** Criando modelos e relacionamento muitos-para-muitos com Django
- [x] **Roteiro 09:** Formulário HTML e o ciclo CRUD com Django
- [x] **Roteiro 10:** Editar e remover: finalizando o ciclo CRUD com Django

---

## Demonstração do Sistema em Execução

### Roteiro — Editar e remover: finalizando o ciclo CRUD com Django (Parte 6)

Nesta parte o ciclo **CRUD** foi concluído na interface pública com **Update** e **Delete**: rotas parametrizadas com `<int:id>`, busca segura com `get_object_or_404`, reaproveitamento do `MensagemForm` com `instance` e extração de `_aplicar_tags` na edição, além da página de confirmação e exclusão via `POST` protegida por `{% csrf_token %}`.

**Página inicial com mensagens e ações de editar e remover**
![Página inicial com mensagens e links editar e remover - Parte 6](backend/demo-django/docs/images/roteiro6a.png)[cite: 5]

**Confirmação antes de remover mensagem**
![Tela de confirmação de remoção de mensagem - Parte 6](backend/demo-django/docs/images/roteiro6b.jpg)[cite: 4]

**Caso de borda: ID inexistente retornando 404**
![Página 404 ao acessar /mensagens/9999/editar/ - Parte 6](backend/demo-django/docs/images/roteiro6c.png)[cite: 3]

---

## 🛠️ Tecnologias
- HTML5 / CSS3
- Tailwind CSS
- Python / Django
- Git & GitHub
