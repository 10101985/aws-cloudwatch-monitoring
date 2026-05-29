# AWS CloudWatch Monitoring ☁️📊

Configuración de monitoreo profesional en AWS EC2 usando CloudWatch Agent
con métricas de CPU, RAM, disco y logs centralizados en la nube.

## Infraestructura configurada

| Componente | Detalle |
|---|---|
| Instancia EC2 | i-02d98a9ed249b0dbe — t3.micro Ubuntu 22.04 |
| IP Elástica | 18.229.87.213 (fija — no cambia al reiniciar) |
| Región | sa-east-1 (São Paulo) |
| Agente | Amazon CloudWatch Agent v1.300067 |
| Rol IAM | CloudWatchAgentRole con CloudWatchAgentServerPolicy |

## Métricas monitoreadas

- **CPU** — uso idle, user y system cada 60 segundos
- **Disco** — porcentaje usado e inodos libres en /
- **RAM** — porcentaje usado y memoria disponible
- **Logs** — /var/log/syslog enviado al log group mi-servidor-logs

## Arquitectura
[EC2 Ubuntu] → [CloudWatch Agent] → [AWS CloudWatch]
├── Métricas (CPU, RAM, Disco)
└── Logs (mi-servidor-logs)
## Comandos clave

```bash
# Ver estado del agente
sudo systemctl status amazon-cloudwatch-agent

# Reiniciar agente
sudo systemctl restart amazon-cloudwatch-agent

# Ver logs del agente
sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log

# IP Elástica — siempre la misma
ssh -i ~/.ssh/mi-clave-aws.pem ubuntu@18.229.87.213
```

## Comandos AWS CLI usados

```bash
# Crear IP Elástica
aws ec2 allocate-address --domain vpc

# Asociar IP a instancia
aws ec2 associate-address \
  --instance-id i-02d98a9ed249b0dbe \
  --allocation-id eipalloc-076c265dfac46a0a3

# Crear rol IAM para CloudWatch
aws iam create-role \
  --role-name CloudWatchAgentRole \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}'

# Adjuntar política CloudWatch
aws iam attach-role-policy \
  --role-name CloudWatchAgentRole \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy

# Crear perfil de instancia
aws iam create-instance-profile \
  --instance-profile-name CloudWatchAgentProfile

# Asociar rol al perfil
aws iam add-role-to-instance-profile \
  --instance-profile-name CloudWatchAgentProfile \
  --role-name CloudWatchAgentRole

# Asignar perfil a EC2
aws ec2 associate-iam-instance-profile \
  --instance-id i-02d98a9ed249b0dbe \
  --iam-instance-profile Name=CloudWatchAgentProfile
```

## Tecnologías

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat&logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

## Autor
Cristian Robledo Macleood — [LinkedIn](https://www.linkedin.com/in/cristian-robledo-macleood-7538331b5/) | [Portfolio](https://10101985.github.io/web-portfolio-personal)
