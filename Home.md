Aqui estão alguns dos comandos básicos do Git que você pode usar para iniciar e gerenciar seu repositório:

1. **git config**: Configura as informações do usuário, como nome e e-mail, que são necessárias para identificar o autor dos commits. Exemplo: 
   ```bash
   git config --global user.name "Seu Nome"
   git config --global user.email "seuemail@exemplo.com"
   ```

2. **git init**: Inicializa um novo repositório Git em um diretório existente. Esse é o primeiro comando usado ao começar a trabalhar com o Git.
   ```bash
   git init
   ```

3. **git clone**: Cria uma cópia de um repositório remoto já existente. Esse comando também configura automaticamente o repositório remoto para o repositório clonado.
   ```bash
   git clone <URL_do_repositório>
   ```

4. **git add**: Adiciona arquivos ao stage (preparando-os para o commit). Exemplo para adicionar um arquivo específico ou todos os arquivos:
   ```bash
   git add nome_do_arquivo
   git add .
   ```

5. **git commit**: Realiza um commit dos arquivos que foram adicionados ao stage, criando um novo snapshot no histórico do projeto.
   ```bash
   git commit -m "Mensagem do commit"
   ```

6. **git status**: Exibe o status dos arquivos no repositório, mostrando quais foram modificados, quais estão preparados para commit, etc.
   ```bash
   git status
   ```

7. **git branch**: Gerencia as ramificações (branches) no repositório. Você pode criar, listar ou deletar branches.
   ```bash
   git branch <nome_do_branch>
   git branch -d <nome_do_branch> (deleta um branch)
   ```

8. **git checkout**: Usado para trocar de branch ou verificar um commit específico.
   ```bash
   git checkout <nome_do_branch>
   ```

9. **git pull**: Baixa as mudanças de um repositório remoto e as mescla com seu branch atual.
   ```bash
   git pull
   ```

10. **git push**: Envia suas alterações para o repositório remoto.
   ```bash
   git push
   ```