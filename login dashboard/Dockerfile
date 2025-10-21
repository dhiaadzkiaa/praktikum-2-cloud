# Gunakan image nginx ringan
FROM nginx:alpine

# Hapus file default
RUN rm -rf /usr/share/nginx/html/*

# Salin file proyek
COPY . /usr/share/nginx/html

# Salin konfigurasi nginx custom
COPY default.conf /etc/nginx/conf.d/default.conf

# Buka port 8081
EXPOSE 8081

# Jalankan nginx
CMD ["nginx", "-g", "daemon off;"]
