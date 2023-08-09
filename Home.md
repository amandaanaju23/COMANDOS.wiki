
***
## # 1- Comandos basicos Linux

_**Comando para navegar entre arquivos:**_ Para navegar pelos arquivos e diretórios Linux, use o comando **cd**. Ele requer ou um caminho completo ou o nome de um diretório, dependendo do diretório atual em que você estiver.

Use **cd ..** (com dois pontos seguidos) para subir diretório acima

Use **cd ~[username]** para acessar o diretório inicial de outro usuário.

Use **cd– (com um hífen)** para mover para os diretórios anteriores.

**_Comando para criar pastas:_** Use o comando mkdir para criar um ou vários diretórios de uma só vez e definir permissões para cada um deles. 

Aqui está a sintaxe básica:

**mkdir [opção] nome_do_diretório**

Por exemplo, você deseja criar um diretório chamado **Music:**

**mkdir Music**

_**Comando para deletar pastas:**_ Para excluir permanentemente um diretório vazio, use o **[comando rmdir]**. Lembre-se de que o usuário que executa esse comando deve ter privilégios sudo no diretório pai.

Por exemplo, você deseja remover um subdiretório vazio chamado personal1 e sua pasta principal mydir:

**rmdir -p mydir/personal1**

**_Comando para exibir arquivos:_** O comando **ls** é usado para visualizar conteúdos em um diretório. Por padrão, esse comando vai mostrar os conteúdos apenas do diretório atual em que você estiver.

Se você quiser ver o conteúdo de outros diretórios, digite **ls** e, então, o caminho do diretório. Por exemplo, digite **ls /home/username/Document**s para ver os conteúdos de Documents.

Existem variações que você pode usar com o comando **Is**:

**ls -R** vai listar todos os arquivos nos subdiretórios.
**ls -a** vai mostrar todos os arquivos ocultos.
**ls -lh** vai listar todos os tamanhos de arquivos em formatos fáceis, como MB, GB ou TB.

_**Comando para copiar arquivos:**_ Use o comando **cp** para copiar arquivos ou diretórios e seu conteúdo. Abaixo, listamos alguns exemplos.

Para copiar um arquivo do diretório atual para outro, digite **cp** seguido do nome do arquivo e do diretório de destino. Por exemplo:

**cp nomedoarquivo.txt /home/username/Documents**

Para copiar arquivos para um diretório, digite os nomes dos arquivos seguidos do diretório de destino:

**cp nomedoarquivo1.txt nomedoarquivo2.txt nomedoarquivo3.txt /home/username/Documents**

**_Comando para mover arquivos:_** O uso mais comum do comando **mv** é mover arquivos, mas ele também pode ser usado para renomear arquivos.

Basta digitar mv seguido do nome do arquivo e do diretório de destino. Por exemplo, você deseja mover o arquivo **nomedoarquivo.txt** para o diretório **/home/username/Documents:**

**mv nomedoarquivo.txt /home/username/Documents**.

Você também pode usar o **[comando mv]** para renomear um arquivo:

**mv nomedoarquivo_antigo.txt nome_novo.txt**

_**Comando para listar arquivos e diretorios:**_ **ls**

_**Comando para criar um arquivo:**_ **cat**

_**Comando para exibir conteúdo do arquivo criado cat:**_ **cat test.txt teste2.txt**


referencia:https://www.hostinger.com.br/tutoriais/comandos-linux