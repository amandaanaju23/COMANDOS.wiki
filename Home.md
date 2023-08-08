
***
## # 1- Comandos basicos Linux

_**Comando para navegar entre arquivos:**_ Para navegar pelos arquivos e diretórios Linux, use o comando **cd**. Ele requer ou um caminho completo ou o nome de um diretório, dependendo do diretório atual em que você estiver.

Use **cd ..** (com dois pontos seguidos) para subir diretório acima

Use **cd ~[username]** para acessar o diretório inicial de outro usuário.

Use **cd– (com um hífen)** para mover para os diretórios anteriores.

_**Comando para criar pastas:**_ Use o comando mkdir para criar um ou vários diretórios de uma só vez e definir permissões para cada um deles. 

Aqui está a sintaxe básica:

**mkdir [opção] nome_do_diretório**

Por exemplo, você deseja criar um diretório chamado **Music:**

**mkdir Music**

_**Comando para deletar pastas:**_ Para excluir permanentemente um diretório vazio, use o **[comando rmdir]**. Lembre-se de que o usuário que executa esse comando deve ter privilégios sudo no diretório pai.

Por exemplo, você deseja remover um subdiretório vazio chamado personal1 e sua pasta principal mydir:

**rmdir -p mydir/personal1**

**_Comando para exibir arquivos:_** Digite o comando ** ls -t** para listar os arquivos ou diretórios e ordená-los pela última data e hora de modificação em ordem descendente (do maior para o menor).
__