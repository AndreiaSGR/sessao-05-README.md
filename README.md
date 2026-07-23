# sessao-05-README.md
Análise de Vulnerabilidades em Linux e Ferramentas de Auditoria

## Resultado auditoria

<img width="800" height="878" alt="Captura de ecrã 2026-07-23 110019" src="https://github.com/user-attachments/assets/b7bbc7b0-d8f5-45da-87e7-3be1fab0fd44" />
<img width="778" height="534" alt="Captura de ecrã 2026-07-23 110645" src="https://github.com/user-attachments/assets/82c0d031-8b85-4174-8b2f-ba7f789f3060" />

### Warnings e Suggestions relevantes
<img width="1290" height="897" alt="image" src="https://github.com/user-attachments/assets/c7e79f87-d2e0-4945-9bb0-830f9dce3c41" />
<img width="1318" height="920" alt="Captura de ecrã 2026-07-23 113343" src="https://github.com/user-attachments/assets/4e7b3d9a-4f7c-4c15-8267-50f2b88ae86f" />
<img width="1302" height="923" alt="Captura de ecrã 2026-07-23 113358" src="https://github.com/user-attachments/assets/bbdbb580-8020-47e6-96c5-630f21a11228" />
<img width="1168" height="929" alt="Captura de ecrã 2026-07-23 113418" src="https://github.com/user-attachments/assets/3e971793-a928-42fe-84c9-ea338a1e63d1" />

#### Vulnerabilidade 1
<img width="781" height="74" alt="Captura de ecrã 2026-07-23 111404" src="https://github.com/user-attachments/assets/6b0a4ae4-f6d2-46fc-9b9e-8ce9d68866e7" />

Como resolver? Configurar uma palavra-passe no GRUB para proteger o menu de arranque.
Passos principais:
Gerar uma palavra-passe encriptada para o GRUB.
Adicionar essa palavra-passe ao ficheiro de configuração do GRUB.
Atualizar a configuração do GRUB com o comando sudo update-grub.
Reiniciar o sistema e verificar se o GRUB pede autenticação para alterações.
Resultado esperado: O menu de arranque fica protegido contra alterações não autorizadas por pessoas com acesso físico ao equipamento.

#### Vulnerabilidade 2
<img width="797" height="72" alt="Captura de ecrã 2026-07-23 111507" src="https://github.com/user-attachments/assets/c6cb951f-60fa-42b9-92fd-6a894396e057" />

Como resover? Instalar e configurar um módulo PAM de qualidade de passwords, como libpam-pwquality.
Passos principais:
Instalar o módulo com sudo apt install libpam-pwquality -y.
Editar o ficheiro /etc/security/pwquality.conf.
Definir regras como comprimento mínimo e obrigatoriedade de letras maiúsculas, minúsculas, números e caracteres especiais.
Testar a alteração de uma password para confirmar que as novas regras estão ativas.
Resultado esperado: Os utilizadores passam a ser obrigados a criar passwords mais fortes, aumentando a segurança do sistema.
