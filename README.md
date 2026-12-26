# Help Desk com GLPI
Miguel Nanga Manuel · BBytes Enterprise IT Lab · 26 de dezembro de 2026


## Objetivo e ambiente
O portal institucional e o Help Desk partilham um servidor Ubuntu. A partir do Windows 10, o utilizador abre um pedido e o técnico regista o diagnóstico, a intervenção e o teste de recuperação. O laboratório usa máquinas virtuais no VirtualBox e dados de demonstração.


## Preparação do servidor
O ponto de partida é a Aula 02, com Apache, PHP-FPM e MariaDB instalados. No Ubuntu, confirmar os serviços e testar a conta local da base de dados já criada.
```bash
systemctl is-active apache2 php8.5-fpm mariadb
mariadb -u glpi_user -p -D glpi -e "SELECT DATABASE();"
```
O primeiro comando deve devolver active três vezes. No segundo, -u escolhe a conta, -p pede a palavra-passe sem a mostrar, -D seleciona a base e -e executa a consulta. O resultado esperado é glpi.


## Instalação inicial em diretório novo
Este bloco serve para reproduzir o laboratório numa instalação nova. Se /var/www/glpi já existir, parar antes de copiar. Não repetir a instalação numa instância em uso.
```bash
mkdir -p ~/glpi-lab && cd ~/glpi-lab
url=https://github.com/glpi-project/glpi/releases/download
curl -fLO "$url/12.0.3/glpi-12.0.3.tgz"
gzip -t glpi-12.0.3.tgz && tar -xzf glpi-12.0.3.tgz
sudo mkdir /var/www/glpi && sudo cp -R glpi/. /var/www/glpi/
cd /var/www/glpi
ls -ld config files public
```
O curl deteta erros HTTP, segue redirecionamentos e mantém o nome do ficheiro. O gzip testa a compressão e o tar extrai o arquivo. O cp -R copia todo o conteúdo de glpi/. sem criar uma pasta glpi adicional. Cada && exige sucesso do comando anterior.


## Permissões para o instalador
Confirmar que a pasta atual é /var/www/glpi e que as três pastas acima existem. No laboratório, o PHP-FPM usa a conta www-data.
```bash
sudo chown -R www-data:www-data config files
sudo chmod 700 config files
```
O chown -R atribui estas duas árvores ao serviço. O modo 700 reserva o acesso aos diretórios ao proprietário. Depois da instalação, rever a escrita em config.

---

## Dois sites no mesmo servidor
O Apache lê o nome pedido pelo navegador e escolhe o VirtualHost correspondente. A raiz pública do GLPI é a pasta public. Os dados e a configuração ficam fora dela.


## Configuração do Apache no Ubuntu
Criar /etc/apache2/sites-available/glpi.conf com o seguinte conteúdo. Preservar o ficheiro bbytes.conf do portal institucional.
```apache
<VirtualHost *:80>
    ServerName glpi.bbytes.test
    DocumentRoot /var/www/glpi/public
    <Directory /var/www/glpi/public>
        Require all granted
        RewriteEngine On
        RewriteCond %{HTTP:Authorization} ^(.+)$
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/glpi-error.log
    CustomLog ${APACHE_LOG_DIR}/glpi-access.log combined
</VirtualHost>
```
A regra envia os pedidos sem ficheiro físico para o index.php e preserva os parâmetros. Os registos de acesso e de erro ficam separados dos do portal.
```bash
sudo a2enmod rewrite
sudo a2ensite glpi.conf
sudo apache2ctl configtest && sudo systemctl reload apache2
sudo apache2ctl -S
```
Os dois primeiros comandos ativam o módulo e o site. O Apache só recarrega se a sintaxe for válida. A opção -S mostra os dois nomes configurados.


## Acesso pelo Windows 10
Abrir C:\Windows\System32\drivers\etc\hosts como administrador. Manter as entradas existentes e associar ambos os nomes ao endereço interno do Ubuntu.
```text
192.168.56.10 bbytes.test glpi.bbytes.test
```
Abrir http://glpi.bbytes.test na rede isolada. Escolher Instalar, validar os requisitos e selecionar localhost, a conta glpi_user e a base vazia glpi. Para entrar no painel, usar a conta administrativa do GLPI. Alterar as palavras-passe iniciais e testar o novo administrador antes de desativar contas predefinidas.

---

## Atendimento e diagnóstico
Em Administração, criar os grupos e associar as contas aos respetivos perfis. Miguel administra a plataforma, Carlos Manuel atua como técnico e Ana, Pedro e Maria abrem os pedidos em Self-Service.


## Inventário e fluxo de trabalho
Em Recursos → Computadores, registar o servidor e os cinco postos simulados. Em Recursos → Impressoras, registar BBYTES-PRT01 e BBYTES-PRT02. Confirmar que cada impressora está na categoria certa. Uma VM Windows representa vários postos no exercício.

O requerente descreve o sintoma. Carlos associa o equipamento, avalia o impacto e a urgência, regista o diagnóstico e propõe a solução. O requerente testa e aprova. Os números abaixo identificam exercícios e podem diferir dos IDs gerados pelo GLPI.


## 001   |   Ana Silva perdeu o acesso à Internet
No CMD do Windows, comparar a comunicação interna, a saída por IP e a resolução de nomes.
```cmd
ipconfig /all
route print -4
ping 192.168.56.10
ping 8.8.8.8
nslookup google.com
```
O ipconfig mostra endereços, gateway e DNS. O route lista as rotas IPv4. Os pings testam o caminho interno e externo. O nslookup consulta o DNS.

O servidor interno respondeu aos quatro pedidos. O teste externo e a consulta DNS falharam. Após a revisão da rede, a segunda interface mostrou 10.0.3.15 com gateway 10.0.3.2 e o DNS voltou a responder. A causa exata não ficou isolada. Miguel confirmou a recuperação e o encerramento.


## 002   |   Pedro Santos não conseguia imprimir
Na VM Windows, abrir PowerShell como administrador. Simular a paragem apenas sem impressões pendentes. Se o serviço já estiver parado, saltar o comando de paragem.
```powershell
Get-Service -Name Spooler
Stop-Service -Name Spooler
Get-Service -Name Spooler
Start-Service -Name Spooler
Get-Service -Name Spooler
```
A opção -Name identifica o serviço. Get consulta, Stop interrompe e Start inicia. A captura confirma Running → Stopped → Running. A intervenção foi registada no pedido n.º 4. Não houve teste físico de impressão. Confirmar o estado final na lista do GLPI.

---

## Portal indisponível e avaliação

## 003   |   Maria Costa reporta falha no portal
Simulação controlada no laboratório. Confirmar primeiro que ambos os sites respondem. Editar apenas o VirtualHost de bbytes.test em /etc/apache2/sites-available/bbytes.conf e acrescentar a linha seguinte antes de </VirtualHost>.
```apache
Redirect 503 /
```
Validar a configuração e recarregar. Os pedidos com -I consultam os cabeçalhos e -H indica ao Apache qual dos sites deve responder. O tail mostra as dez últimas linhas do registo de acesso.
```bash
sudo apache2ctl configtest && sudo systemctl reload apache2
systemctl is-active apache2
curl -I -H "Host: bbytes.test" http://192.168.56.10
curl -I -H "Host: glpi.bbytes.test" http://192.168.56.10
sudo tail -n 10 /var/log/apache2/bbytes-access.log
```
O portal deve devolver 503 e o GLPI deve continuar acessível. Para recuperar, remover apenas a linha temporária e repetir o bloco. Confirmar HTTP 200 no portal, abrir os dois sites pelo Windows e pedir a Maria que valide o acesso. O exercício foi dado como concluído. Os códigos HTTP finais são critérios de validação, sem captura anexada.


## Avaliação prática   |   2 pontos por resposta
1. Como é que o Apache distingue os dois sites no mesmo IP?
2. Porque é que o primeiro incidente exigia verificar a rota e o DNS?
3. O que prova o estado Running do Spooler e que teste faltou?
4. Como pode o Apache estar ativo e devolver 503 apenas no portal?
5. Quem propõe a solução no GLPI e quem confirma que o problema ficou resolvido?


## Evidências para o portfólio
Guardar a lista de tickets com o estado final, as consultas DNS antes e depois, o histórico do Spooler e os testes HTTP. Ocultar credenciais, dados pessoais e identificadores desnecessários. Identificar os incidentes simulados e documentar os resultados observados.


## Referências técnicas
[GLPI · Instalação](https://glpi-install.readthedocs.io/en/latest/install/index.html)
[GLPI · Configuração do Apache](https://glpi-install.readthedocs.io/en/latest/prerequisites.html)
[Apache · Diretiva Redirect](https://httpd.apache.org/docs/2.4/mod/mod_alias.html#redirect)
