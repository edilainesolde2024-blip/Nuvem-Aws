# 🚀 Hospedagem do Node-RED na AWS (EC2 + Docker)

## 💻 1. Dimensionamento e Sistema Operacional

* **Instância Recomendada:** `t3.small` (2 vCPUs e 2 GB de RAM)
  * **Por que não a `t3.micro`?** O Node-RED consome mais memória à medida que adicionamos fluxos e painéis. A `t3.micro` (1 GB) é muito limitada e pode travar por falta de RAM. A `t3.small` garante estabilidade e bom desempenho.
* **Sistema Operacional (AMI):** `Ubuntu Server` ou `Amazon Linux`
  * **Por que?** São sistemas leves, seguros e os mais populares para rodar o Docker, facilitando o suporte e a instalação.

---


Os containers são efêmeros (descartáveis). Se o container do Node-RED for reiniciado ou atualizado, todos os seus fluxos seriam apagados. 

No Node-RED, tudo fica salvo internamente na pasta `/data`. Para não perder nada, usamos um **Docker Volume** para conectar essa pasta ao disco rígido da máquina virtual (**EBS** da EC2).

### 🛠️ Comando para Rodar na EC2:

```bash
docker run -d -p 1880:1880 --name node_red --restart always -v /home/ubuntu/node_red_data:/data nodered/node-red
```

* **O Segredo (`-v`):** O trecho `-v /home/ubuntu/node_red_data:/data` cria uma "ponte". Tudo o que o Node-RED salvar internamente em `/data` será gravado fisicamente na pasta `/home/ubuntu/node_red_data` do seu EBS.
* **Segurança:** Se o container for deletado ou atualizado, seus fluxos continuam salvos no disco da AWS. Basta subir um novo container apontando para a mesma pasta.
