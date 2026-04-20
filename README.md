# APRENDIZADO GIT

- INICIO DE TUDO  ARRUMA O USUARIO :
$ git config --global user.name "Your Name Comes Here"
$ git config --global user.email you@yourdomain.example.com

- IMPORTANDO 1 PROJETO - E INICIANDO 1 NOVA BRANCH NELE :
$ cd project
$ git init

( NOTA-SE QUE ELE PRECISA CRIAR 1 ARQUIVO CHAMADO .GIT ) 

- ADICIONANDO OS ARQUIVOS / PASTAS NO .git ( nota-se que isso adicionar tudo) para ignorar usamos o arquivo  .gitignore ( lembro disso por causa do vasamento do claude IA )  :
$ git add .

- APOS ADICIONADO VOCE DA 1 COMMIT  PARA CRIAR 1 ESTAGIO PERAMENTE:

$ git commit

- ALTERANDO SE VC CRIAR 1 NOVO ARQUIVO PRECISARA ADICIONA-LO MANUALMENTE DPS COM :
$ git add file1 file2 file3

- CHECAMOS SE ADICIONOU O ARQUIVOS OBSERVANDO NO CACHE :
$ git diff --cached 
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)

	modified:   file1
	modified:   file2
	modified:   file3

- IMPORTANTE VALE RESSALTAR SE PRECISAR ALTERAR ALGO ALTERE ANTES LOGO APOS ( USAMOS O COMMIT PARA FIXAR OS NOVOS ARQUIVOS ADICIONADOS ):
$ git commit 

- UMA ALTERNATIVA AO INVES DE ADICIONAR 1 POR 1 - PODEMOS UTILIZAR ESTE COMANDO PRA ADICIONAR TUDO :
$ git commit -a


- PARA CHECAR O LOG DE 1 REPOSITORIO GIT USAMOS :
$ git log

- CHECAR O diffs ( cached ) passo a passo doq aconteceu :
$ git log -p 
    ou 1 log mas completo
    
$ git log --stat --summary


# LIDANDO COM BRANCHES 

- Criando 1 Branch :
$ git branch [ nome da branch ]

- Checar as branches disponiveis :
$ git branch

- Trocando pra Branch :
$ git switch [ nome da branch ]

- Agora sinta-se livre pra criar 1 arquivo ou editar depois comita nesta branch isolada :
$ git commit -a 

- Finalizou ficou legal - junta as branchs agr com :
$ git merge [ nome da branch ]
( se der td certo vai aparecer ok se der problema , vai aparecer la no cache do diff )
$ git diff 

- DEPOIS DISSO VC PODE DELETAR A BRANCH E TA SAFE :
$ git branch -d [ nome da branch ] 





# CONFIGURACAO DO AMBIENTE 
📘 CONFIGURAR GIT + SSH + CRIAR REPO
⚙️ INSTALAR TUDO

Explicação: instala git e CLI do GitHub

sudo pacman -S git github-cli

👤 CONFIGURAR USUÁRIO

Explicação: define quem está fazendo os commits

git config --global user.name "Seu Nome"
git config --global user.email "seuemail@gmail.com"

🔑 CRIAR CHAVE SSH

Explicação: permite conectar sem senha

ssh-keygen -t ed25519 -C "seuemail@gmail.com"

🔌 ATIVAR SSH

Explicação: carrega sua chave no sistema

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

📋 COPIAR CHAVE

Explicação: você vai colar isso no GitHub

cat ~/.ssh/id_ed25519.pub


👉 Cola aqui:
https://github.com/settings/keys

✅ TESTAR SSH

Explicação: verifica se conectou

ssh -T git@github.com

🤖 LOGIN NO GH CLI

Explicação: conecta terminal com GitHub

gh auth login


Escolhe:

GitHub.com
SSH
🔒 FORÇAR SSH

Explicação: garante que não usa HTTPS

gh config set -h github.com git_protocol ssh

🚀 CRIAR REPOSITÓRIO
📁 DENTRO DO PROJETO

Explicação: cria repo já com push automático

git init
git add .
git commit -m "init"
gh repo create nome-do-repo --public --source=. --push

🔄 USAR DEPOIS

Explicação: salvar mudanças

git add .
git commit -m "update"
git push

🔥 RESUMO
SSH = sem senha
gh repo create = cria repo pelo terminal
--source=. --push = já sobe tudo
