Seja Bem-Vindo ao exatasoft.com Wiki!
# Como copiar pastas e arquivos ignorando todos os arquivos de uma determinada extensão no Windows 10?

Você pode usar os seguintes comandos no prompt do windows:
Tem um script pronto para baixar, no final desta "resposta" …

## (i) Ignorando apenas uma extensão:

echo .ext1 > arq.txt & xcopy /E/C/Q/Y/I /EXCLUDE:arq.txt "origem" "destino"

## (ii) Ignorando mais de uma extensão:

(echo .ext1 & echo .ext2 ) > arq.txt & xcopy /E/C/Q/Y/I /EXCLUDE:arq.txt "origem" "destino"

Você apenas terá que alterar as partes em negrito acima.

Onde:

Origem é pasta onde estão os arquivos de origem, os que serão copiados.

Destino é pasta para onde serão copiados . (Esta pasta ou caminho deve existir!)

ext1 e ext2 são os tipos de extensão a serem ignorados.

A opção /E serve para copiar todas as subpastas da pasta de origem.

———————————————————————

## Exemplos de como usar os comandos acima:

### Exemplo1: (ignorando apenas uma extensão)

No windows(7/8.x/10),

Tecle: "Botão Iniciar" + "R"

Na caixa de texto, digite cmd

Tecle: ENTER

Copie e cole na tela que abrir o seguinte comando:

echo .txt > arq.txt & xcopy /E/C/Q/Y/I /EXCLUDE:arq.txt  "%USERPROFILE%\Downloads"  "%USERPROFILE%\Documentos" 
O comando acima irá copiar todo o conteúdo da sua pasta de downloads, ignorando os arquivos com extensão ".txt" (de texto), para sua pasta de documentos do windows.

Obs: %USERPROFILE% é o caminho padrão da sua pasta de "usuário" do windows.

Mas, você pode usar a pasta que desejar:

echo .jpg > arq.txt & xcopy /E/C/Q/Y/I /EXCLUDE:arq.txt  "C:\PastaA"  "C:/PastaB"  
 
Neste caso: temos .jpg como a extensão a ser ignorada, 
            a pasta de origem sendo a PastaA  
            e a de destino sendo a PastaB 
Ignorando mais de uma extensão:

### Exemplo2: (ignorando duas extensões)

(echo .txt & echo .jpg) > arq.txt & xcopy /E/C/Q/Y/I /EXCLUDE:arq.txt  "%USERPROFILE%\Downloads"  "%USERPROFILE%\Documentos" 
Exemplo3: (ignorando três extensões)

(echo .txt & echo .jpg & echo .bmp) > arq.txt & xcopy /E/C/Q/Y/I /EXCLUDE:arq.txt  "%USERPROFILE%\Downloads"  "%USERPROFILE%\Documentos" 
Obs: Quando for apenas testar os comandos recomendo retirar a opção /E . A opção /E serve para copiar todas as subpastas e isso pode demorar bastante dependendo do tamanho do conteúdo da sua pasta de downloads. Quando for "para valer" deixe esta opção indicada.

Se precisar parar a execução do comando, tecle CRTL + C

Para um uso constante crie um arquivo de lote (.bat), copie e cole o comando nele, alterando conforme as suas necessidades. Exemplo: crie um arquivo chamado copiar.bat copie o comando, altere como desejar e salve em uma pasta. Aí só clicar pelo windows (não precisa entrar no cmd).

Espero ter ajudado!

Prof. Marcelo Brito.
### Meu Website:
[Exatas & Software](https://exatasoft.com) 

### Quora:
[Marcelo Brito - Quora em Inglês](https://www.quora.com/profile/Marcelo-Brito-47)

[Marcelo Brito - Quora em Português](https://pt.quora.com/profile/Marcelo-Brito-31)

### Resolvi criar este escript, roda no cmd (prompt do windows):

Baixe aqui: [Copiar.bat](https://exatasoft.com/files/copiar.bat)

Ou, se preferir, copie e cole no "bloco de notas" o script baixo

e salve com nome de copiar.bat (extensão .bat e não .txt)
`@echo off 

REM  *************************************** 

REM  * Script - copiar.bat                 * 

REM  * Autor: Prof. Marcelo Brito.         * 

REM  * Data : 13/04/2023                   * 

REM  * Sobre: script para copiar uma pasta * 

REM  *        e suas subpastas, ignorando  * 

REM  *        arquivos de uma determinada  * 

REM  *        extensao.                    * 

REM  *************************************** 
echo  _________________________________ 
echo [  ___  __  ____  __   __   ____  ] 
echo [ / __)/  \(  _ \(  ) / _\ (  _ \ ] 
echo [( (__(  O )) __/ )( /    \ )   / ] 
echo [ \___)\__/(__)  (__)\_/\_/(__\_) ] 
echo [                by Marcelo Brito ] 
echo [_________________________________] 
if [%1]==[]  goto ajuda 
if [%2]==[]  goto ajuda 
if [%3]==[]  goto ajuda 
echo .%1 > q.txt & xcopy /E/C/Q/Y/I/EXCLUDE:q.txt "%2" "%3" 
del q.txt 
echo. 
goto fim 
:ajuda 
echo. 
echo  __________________________________________________ 
echo [    Sintaxe incorreta ou faltando argumentos!     ] 
echo **************************************************** 
echo *               Sintaxe - Ajuda                    * 
echo *                                                  * 
echo * Copiar ext origem destino                        * 
echo *                                                  * 
echo * Onde:                                            * 
echo *  ext     =  extensao a ser ignorada.             * 
echo *  origem  =  pasta de origem  (caminho completo)  * 
echo *  destino =  pasta de destino (caminho completo)  * 
echo *                                                  * 
echo * Exemplo: copiar txt c:/PastaA  c:/PastaB         * 
echo *                                                  * 
echo **************************************************** 
:fim 
echo [ Prof. Marcelo Brito - www.exatasoft.com ] 
echo.  
echo [ Script Finalizado!!! ] 
echo. 
pause 
cls 
REM ******************* Fim Script **********************
`
