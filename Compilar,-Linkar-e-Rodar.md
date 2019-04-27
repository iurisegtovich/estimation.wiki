Temos um Makefile com receitas para compilar os codigos do estimation linkar tudo com a gsl e rodar o executavel.
O arquivo Makefile está com receitas para três operações:

operações: build run debug clean

combilar:

make

make build

rodar

make run

obs, para recompilar e rodar:

make build run

abrir no debugger

make debug
make build debug

apagar objetos compilados
make clean

O arquivo Makefile está com receitas para duas configurações:

configurações: safe fast

make mode=safe (default)
make mode=fast


