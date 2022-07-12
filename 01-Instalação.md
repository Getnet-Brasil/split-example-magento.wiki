# Instalação

## Antes iniciar
É recomendável que faça um full backup de sua loja e banco de dados antes de iniciar.

## Métodos de instalação
O método recomendado é via Composer, no entanto caso queira também fazer uma instalação ou ainda via Git clone.

### Via Composer
Na pasta do projeto execute:
<details>
<summary>
<i>Para Magento 2.4+</i>
</summary>

```ssh
composer require getnetadquirencia/split-example-magento:100.2
php bin/magento setup:upgrade
```
</details>

<details>
<summary>
<i>Para Magento 2.3.x</i>
</summary>

```ssh
composer require getnetadquirencia/split-example-magento:100.1
php bin/magento setup:upgrade
```

</details>

Após a instalação pelo composer:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```
### Via Upload de arquivos
> :warning: **Atenção**: Este módulo possuí depedências que não são resolvidadas em uma instalação manual.

#### Dependências
1. [PaymentMagento](https://github.com/getnet-adquirencia/payment-magento)
2. [SubSellerMagento](https://github.com/getnet-adquirencia/sub-seller-magento)

#### Etapas

1. Na raiz de seu site crie a pasta

```sh
app/code/Getnet/SplitExampleMagento
```

2. Faça download de acordo com a versão usada:

[Magento 2.3.x](https://github.com/getnet-adquirencia/split-sample-magento/archive/refs/heads/Magento@2.3.zip) 

[Magento 2.4.x](https://github.com/getnet-adquirencia/split-sample-magento/archive/refs/heads/Magento@2.4.zip)

Descompacte o arquivo recebido.

3. Envie o conteúdo da pasta obtida no download para dentro da pasta SplitExampleMagento que você criou em app/code/Getnet/SplitExampleMagento

4. Você deverá registrar o módulo, rodando, também na pasta principal do sua Magento, o comando:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```

### Via Git

1. Clone o repositório:

#### Por ssh
```sh
git clone git@github.com:getnet-adquirencia/split-sample-magento.git app/code/Getnet/SplitExampleMagento
```
#### Por http
```sh
git clone https://github.com/getnet-adquirencia/split-sample-magento.git app/code/Getnet/SplitExampleMagento
```

2. Registrar o módulo
```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```