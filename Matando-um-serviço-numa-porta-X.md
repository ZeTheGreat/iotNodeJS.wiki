# Matando um serviço numa porta X
Nesta página vamos aprender como encontrar e matar um processo que esta rodando em uma determinada porta.

### Primeiro passo: Achar o PID do processo
    lsof -i -P | grep -i PORT 
Executando este comando e trocando PORT pela porta desejada voce tera todos os PID de processos na porta em execução.

### Segundo passo: Matar o processo
    kill -9 'PID'
Agora executando este segundo comando e trocando PID pelo PID do processo encontrado no comando anteriror você podera encerrar o processo e liberar a porta!

Pronto! Simples e fácil.