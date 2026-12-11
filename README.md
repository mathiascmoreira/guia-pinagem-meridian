# Guia de pinagem

Página de estudo com acesso por código.

O conteúdo de `index.html` é criptografado (AES-256-GCM, chave derivada do código de acesso com PBKDF2-SHA256, 600 000 iterações) e só é decifrado no navegador de quem digita o código. Sem o código, o arquivo não pode ser lido.
