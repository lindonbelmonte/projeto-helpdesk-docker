### Construir e Executar os Contêineres

1. Abra o terminal integrado do VS Code (`Ctrl + '`) dentro da pasta `projeto-helpdesk-docker`.

2. Execute o comando de construção e inicialização:PowerShell
    
docker compose up -d --build
    
3. Aguarde a finalização do build e verifique se ambos os contêineres estão ativos:PowerShell
    
docker compose ps

*(Os contêineres `helpdesk_web` e `helpdesk_db` devem aparecer com status **`Up`**).*
    
4. **Teste no Navegador:** Abra `http://localhost:8080` e cadastre um novo chamado técnico para validar a gravação no banco.
    - *Dica de Troubleshooting:* Se aparecer `Connection refused` nos primeiros segundos, aguarde 10 segundos e atualize a página (`F5`), pois o MySQL está finalizando a criação inicial das tabelas do `banco.sql`.
