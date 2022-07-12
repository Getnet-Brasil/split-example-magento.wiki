## Dúvidas Comuns
<details>
<summary>
<i>Por que esse é um módulo de exemplo?</i>
</summary>

A Magento ou Adobe Commerce não é por padrão uma solução de marketplace, para ter essa funcionalidade em sua loja é necessário implementação de módulo de terceiros ou desenvolvimento próprio, para assim criar regras avançadas de cálculo de comissões, composição de frete, gestão de pedidos, gestão de produtos e tantas outras funcionalidades que se faz necessário.

Tento essas características, o nosso módulo irá demonstrar como realizar o repasse do valor, a agregação de produtos, o repasse cálculo do valor de juros ao Sub Seller durante a transação.

Embora tenha um recurso de cálculo de repasse de frete nesse módulo, esse é possivelmente uma lógica que dificilmente será usado em cenário real. O recurso implementado baseia-se no método nativo de "Taxa Fixa", onde para cada item é cobrado um valor x e esse valor é enviado ao sub seller. No entanto em aplicações reais dificilmente essa lógica seria mantida, pois geralmente iria se basear no valor real de custo calculado no método de envio para cada um dos sellers envolvidos.

</details>
<details>
<summary>
<i>Posso usar esse módulo em produção?</i>
</summary>

Embora seja um módulo de exemplo, você pode aplicar esse módulo em sua produção, desde que ele atenda a sua regra de negócio ou o personalizando para atender.

</details>
<details>
<summary>
<i>Quais as regras de split que posso ter com esse módulo?</i>
</summary>

Você pode:
- Repassar um valor percentual ao Sub Seller quando este estiver presente na transação
- **Repassar ou não** o **valor total** do juros de parcelamento ao Sub Seller
- **Repassar ou não** o **valor proporcional** do frete ao Sub Seller estritamente pensado sobre a lógica:
   * Valor **Total do Frete** / Pelo **Número de Itens** do vendedor

</details>

<details>
<summary>
<i>Com quais métodos de pagamento posso realizar o split?</i>
</summary>

Atualmente a Getnet pode realizar o split para:
- Cartão de Crédito
- Cofre (Vault)
- Boleto Bancário

</details>
<details>
<summary>
<i>Como obter suporte?</i>
</summary>

Você pode desde reportar um [issues](https://github.com/elisei/getnet/issues) ou ainda caso precise informar dados restritos encaminhar um email para getnet@o2ti.com

</details>

## Soluções de Problemas
<details>
<summary>
<i>Erro - O pagamento por boleto não está habilitado para esse estabelecimento.</i>
</summary>

Apenas clientes do banco Santander podem emitir boletos.

Caso já seja um cliente do banco Santander entre em contato com seu gerente de contas Santander, para obter:

- Definir o certificado digital como o da Getnet
- O convênio deve estar vinculado a caixa postal da Getnet
- E contrato CISA

Após obtido, deve se encaminhar as informações para suporte da [Getnet](mailto:suporte.edigital@getnet.com.br?subject=Boleto).


</details>

## Compatibilidade

<details>
<summary>
<i>Magento 2.4.0 até 2.4.3-x</i>
</summary>

Compatível com nossa branch [Magento@2.4](https://github.com/getnet-adquirencia/split-example-magento/tree/Magento%402.4) e versionado com 100.2.x.

É necessário ter o cron ativo e configurado.

</details>

<details>
<summary>
<i>Magento 2.3.0 até 2.3.x</i>
</summary>

Compatível com nossa branch [Magento@2.3](https://github.com/getnet-adquirencia/split-example-magento/tree/Magento%402.3) e versionado com 100.3.x.

</details>