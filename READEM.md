# Git e GitHub - Guia Básico

## 📚 Sobre

Este repositório contém informações básicas sobre Git e GitHub, duas ferramentas essenciais para o desenvolvimento de software moderno.

## 🔧 O que é Git?

**Git** é um sistema de controle de versão distribuído que permite:

- Rastrear mudanças no código ao longo do tempo
- Colaborar com outros desenvolvedores
- Manter um histórico completo do projeto
- Trabalhar com branches (ramificações) para desenvolver features isoladamente
- Fazer merge (fusão) de diferentes versões do código

### Principais Comandos Git

```bash
# Configuração inicial
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"

# Inicializar um repositório
git init

# Clonar um repositório
git clone <url-do-repositorio>

# Verificar status
git status

# Adicionar arquivos para staging
git add <nome-do-arquivo>
git add .  # Adiciona todos os arquivos

# Fazer commit
git commit -m "Mensagem do commit"

# Ver histórico de commits
git log

# Criar e mudar para uma nova branch
git checkout -b <nome-da-branch>

# Mudar de branch
git checkout <nome-da-branch>

# Fazer merge de uma branch
git merge <nome-da-branch>

# Enviar mudanças para repositório remoto
git push origin <nome-da-branch>

# Baixar mudanças do repositório remoto
git pull origin <nome-da-branch>
```

## 🌐 O que é GitHub?

**GitHub** é uma plataforma de hospedagem de código baseada em Git que oferece:

- Repositórios remotos para armazenar código
- Ferramentas de colaboração (Issues, Pull Requests)
- Controle de acesso e permissões
- GitHub Actions para CI/CD
- GitHub Pages para hospedagem de sites
- Wiki e documentação

O GitHub revolucionou a forma como desenvolvedores colaboram em projetos de software. Fundado em 2008 e adquirido pela Microsoft em 2018, tornou-se a maior plataforma de desenvolvimento colaborativo do mundo, hospedando milhões de repositórios e conectando desenvolvedores globalmente. Além de ser uma ferramenta técnica, o GitHub funciona como uma rede social para programadores, onde é possível seguir outros desenvolvedores, contribuir com projetos open source, e construir um portfólio profissional através dos repositórios públicos. A plataforma também oferece recursos empresariais robustos, incluindo integração com ferramentas de DevOps, análise de código, e recursos de segurança avançados, tornando-se essencial tanto para projetos pessoais quanto para organizações de grande porte.

### Funcionalidades Principais

#### 1. **Repositórios**
- Armazenamento central do código
- Público ou privado
- Controle de versões com Git

#### 2. **Issues**
- Sistema de rastreamento de bugs
- Solicitação de features
- Discussões sobre o projeto

#### 3. **Pull Requests**
- Propostas de mudanças no código
- Code review antes do merge
- Discussão sobre implementações

#### 4. **Actions**
- Automação de workflows
- CI/CD (Continuous Integration/Continuous Deployment)
- Testes automatizados

## 🚀 Workflow Básico Git/GitHub

1. **Clone** o repositório ou **fork** se não tiver acesso direto
2. **Crie uma branch** para sua feature/correção
3. **Faça as mudanças** necessárias no código
4. **Adicione e commit** suas mudanças
5. **Push** da branch para o GitHub
6. **Abra um Pull Request** para revisão
7. **Merge** após aprovação

## 📝 Boas Práticas

### Commits
- Use mensagens claras e descritivas
- Faça commits pequenos e frequentes
- Use o padrão: `tipo: descrição`
  - `feat: adiciona nova funcionalidade`
  - `fix: corrige bug na autenticação`
  - `docs: atualiza documentação`

### Branches
- Use nomes descritivos: `feature/login-system`, `bugfix/header-layout`
- Mantenha branches pequenas e focadas
- Delete branches após o merge

### Pull Requests
- Inclua descrição clara do que foi implementado
- Adicione screenshots se necessário
- Solicite revisão de outros desenvolvedores

## 🛠️ Configuração Inicial

### 1. Instalar Git
- **Windows**: [git-scm.com](https://git-scm.com/)
- **macOS**: `brew install git`
- **Linux**: `sudo apt install git` ou equivalente

### 2. Configurar Git
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@github.com"
```

### 3. Configurar SSH (Recomendado)
```bash
# Gerar chave SSH
ssh-keygen -t ed25519 -C "seu.email@github.com"

# Adicionar ao ssh-agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Copiar chave pública para o GitHub
cat ~/.ssh/id_ed25519.pub
```

## 📚 Recursos Adicionais

- [Documentação Oficial do Git](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)
- [Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials)
- [Pro Git Book](https://git-scm.com/book)

## 🤝 Contribuindo

1. Fork este repositório
2. Crie uma branch para sua contribuição
3. Faça suas mudanças
4. Abra um Pull Request

---

**Desenvolvido para aprendizado de Git e GitHub** 🚀