# Keylogger (Desafio DIO CyberSegurança 2025)

Objetivo: Estudar o funcionamento de keyloggers e entender como códigos maliciosos atuam na captura de textos, exclusivamente para fins educativos e laboratoriais.

## Aviso Legal
Atividade realizada em ambiente controlado e sem qualquer intenção maliciosa, com finalidade exclusivamente educativa.

**Não me responsabilizo pelo uso indevido desta ferramenta**

**Não execute ataques em redes/serviços sem autorização, isto é crime.**

## Fundamentos

- Este keylogger captura dados do teclado e os envia por e-mail ao atacante. 
Ele foi desenvolvido em Python, que é uma linguagem muito utilizada na área de cybersegurança por conta da sua facilidade de criação de ferramentas robustas com poucas linhas de código, um ponto crucial para acelerar o trabalho de estudiosos da área. Caso queira ver o código na íntegra, [Clique Aqui](keylogger_email.pyw)

- A biblioteca `pynput` foi utilizada pois ela permite controlar, monitorar e automatizar eventos do teclado (permite algumas ações com mouse também), por isso atende ao nosso objetivo (monitorar eventos do teclado do alvo).

- A biblioteca `smtplib ` adiciona a capacidade de envio de e-mails ao código, assim consigo ter acesso aos dados sem precisar acessar fisicamente o computador alvo. Já a `MIMEText`é uma ferramenta que permite formatar os conteúdos de texto de e-mails. 

Caso queira reproduzir este código na sua máquina, não se esqueça de instalar as bibliotecas do cabeçalho. Faça todos os testes em um ambiente controlado e de forma segura, de maneira que ninguém seja prejudicado.

## Medidas de prevenção e mitigação
###### 1. Manter sistema operacional e softwares atualizados, essa é uma dica que muitos usuários estão cansados de ouvir,mas mesmo assim não a praticam. Sistemas atualizados contam com correções de falhas e dificultam a ação de agentes maliciosos.

###### 2. Manter antivírus atualizado, assim ele consegue detectar comportamentos suspeitos de programas rodando no computador. Alguns malwares têm um comportamento característico e através do BBD - behavior based detection - (Detecção baseada em comportamento) é possível  reconhecer esses padrões e prevenir que softwares maliciosos comprometam a segurança de dispositivos.

###### 3. Utilizar 2FA (Autenticação de 2 etapas), assim quando usuários fizerem login nas suas contas será solicitado um segundo passo de confirmação além da senha, adicionando uma camada de segurança.

###### 4. Não instalar softwares suspeitos ou plugar dispositivos desconhecidos no seu computador/smartphone. Existem USB-keyloggers que parecem pen-drives normais ou cabos USB de carregamento, mas são ferramentas maliciosas que podem comprometer sistemas.

##### - Seguir essas medidas já reduz significativamente o risco de infecção por keyloggers e outras ameaças similares.


## Conclusão
Este projeto expandiu minha visão em relação ao funcionamento de um keylogger, um malware relativamente simples de se criar e implementar, mas com grande potencial prejudicial. Seguir os procedimentos de segurança básicos que citei neste projeto já dificulta a ação de atacantes maliciosos e pode evitar o vazamento de dados sensíveis (Dados bancários, senhas, informações pessoais). 

