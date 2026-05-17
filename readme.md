# Pic Gallery Vault

一个简单易用的个人图片上传与画廊展示服务。

## 快速启动

1. 安装依赖：
   ```bash
   pip install -r requirements.txt
   ```

2. 初始化数据库：
   ```bash
   python pic_gallery_vault.py migrate
   ```

3. 创建管理员账号：
   ```bash
   python pic_gallery_vault.py createsuperuser
   ```

4. 启动本地服务：
   ```bash
   python pic_gallery_vault.py runserver
   ```
