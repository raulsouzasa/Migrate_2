## Migration 

Criamos o projeto com o seguinte comando:

<b>composer create-project laravel/laravel fornecedores</b>

No xampp o Apache e o MySql devem estar ligados para a conexão com o banco:

<img width="562" height="76" alt="print 2" src="https://github.com/user-attachments/assets/bd9fe583-9361-48e3-bd96-cedc35d7c2cd" />

Após criar o projeto e o banco no phpMyAdmin, mudaremos o arquivo .env para a conexão:

<img width="342" height="114" alt="print 1" src="https://github.com/user-attachments/assets/3ee25c9a-705e-4eeb-8b2c-d6eb3d0a92e2" />

Agora criarenos a primeira migration pelo terminal:

<b>php artisan make:migration create_cadastro_table</b>

Trocaremos a função up() na migration criada:

<img width="520" height="205" alt="print 4" src="https://github.com/user-attachments/assets/a5d1f603-bad9-483a-aa7d-9de78b83aa7c" />

Faremos o mesmo processo para as demais migrations:

<b>php artisan make:migration create_estoque_table</b>

<img width="727" height="189" alt="print 5" src="https://github.com/user-attachments/assets/1e9f0fd1-04bc-4e4e-8e01-3bbec60458b5" />

<b>php artisan make:migration add_razao_social_and_nome_fantasia_to_cadastro_table</b>

<img width="522" height="136" alt="print 6" src="https://github.com/user-attachments/assets/22619110-849b-4762-b26f-9014c0dbafc5" />

Após isso, executaremos o seguinte comando para adicionar nossas tabelas no banco:

<b>php artisan migrate</b>

<img width="701" height="52" alt="image" src="https://github.com/user-attachments/assets/d30aa193-aca6-4d22-b6c0-33282e99b243" />

<img width="545" height="38" alt="image" src="https://github.com/user-attachments/assets/08163c21-a7af-4867-a2bf-c692cd7efc47" />

