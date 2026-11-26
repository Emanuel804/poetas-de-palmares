# Poetas de Palmares

Site para valorizar e divulgar os poetas e a cultura de Palmares-PE.

## Instalar e rodar em uma VPS

O projeto é um site estático (HTML e CSS), então não precisa de Node.js, banco de dados ou processo de aplicação. Os passos abaixo usam uma VPS com Ubuntu/Debian e Nginx.

### 1. Acessar a VPS e instalar os pacotes

Conecte-se por SSH e instale Git e Nginx:

```bash
ssh usuario@IP_DA_VPS
sudo apt update
sudo apt install -y git nginx
```

### 2. Baixar o projeto

```bash
sudo git clone https://github.com/Emanuel804/poetas-de-palmares.git /var/www/poetas-de-palmares
```

### 3. Configurar o Nginx

Crie um arquivo de configuração para o site:

```bash
sudo nano /etc/nginx/sites-available/poetas-de-palmares
```

Cole a configuração abaixo. Troque `seudominio.com` pelo seu domínio. Se ainda não tiver domínio, pode usar o IP da VPS no `server_name`.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name seudominio.com www.seudominio.com;

    root /var/www/poetas-de-palmares;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Ative o site e valide a configuração:

```bash
sudo ln -s /etc/nginx/sites-available/poetas-de-palmares /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Se a página padrão do Nginx aparecer, desative a configuração padrão e recarregue:

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

Agora o site deve estar disponível pelo domínio ou pelo IP público da VPS. Para usar um domínio, configure os registros DNS `A` (e, se desejado, `AAAA`) para apontar para o IP da VPS.

### 4. Liberar acesso no firewall (se o UFW estiver ativo)

Libere SSH antes de ativar o firewall, para evitar perder o acesso remoto:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw status
```

### 5. Ativar HTTPS (recomendado, com domínio configurado)

Depois que o domínio estiver apontando para a VPS e o site estiver acessível por HTTP, instale o Certbot e solicite o certificado:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d seudominio.com -d www.seudominio.com
```

Siga as instruções do Certbot. Ele configura o HTTPS no Nginx e renova o certificado automaticamente.

## Atualizar o site

Quando houver novas alterações no repositório, atualize os arquivos na VPS:

```bash
cd /var/www/poetas-de-palmares
sudo git pull origin main
```

Como o Nginx serve os arquivos diretamente, normalmente não é necessário reiniciá-lo após uma atualização do conteúdo.
