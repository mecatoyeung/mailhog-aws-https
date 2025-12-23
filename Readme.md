# 1. Ensure that AWS Cloud instance is using public subnet

# 2. Install Docker in EC2 instance
sudo yum install -y docker

# 3. Install Docker Compose
sudo curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose version

# 4. Setup Docker service
sudo systemctl start docker
sudo systemctl enable docker

sudo usermod -aG docker ec2-user

# 5. Run this command in AWS Cloud
sudo docker-compose exec certbot certbot certonly --webroot -w /var/www/certbot -d mailhog.catoyeung.com

sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

sudo dnf install -y docker-ce docker-ce-cli containerd.io

# 6. Update nginx.conf
ssl_certificate     /etc/letsencrypt/live/mailhog.catoyeung.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/mailhog.catoyeung.com/privkey.pem;

# 7. Temporarily enable 80 port by modifying nginx.conf. Remember to update server_name
  listen 80;
  server_name mailhog.catoyeung.com;

  location /.well-known/acme-challenge/ {
    root /var/www/certbot;
  }

# 8. Docker Compose Up
sudo docker-compose up -d

# 9. Update the domain and run this command
sudo docker-compose exec certbot certbot certonly --webroot -w /var/www/certbot -d mailhog.catoyeung.com

# 10. Ensure the AWS EC2 IP is correctly set in DNS

# 10. If need to debug certbot, remember include acme-challenge folder in the root folder