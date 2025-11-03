# 🚀 Atividade Avaliativa Prática 01 – Infraestrutura de TI  

## 👨‍💻 Curso
**Engenharia de Software**  
**Disciplina:** Infraestrutura de TI  
**Professor:** Alysson Ramirez de Freitas Santos  
**Aluno:** Rodolfo Dheymison  
**Turma:** 28M4A  
**Data:** 21/10/2025  

---

## 🎯 Objetivo da Atividade
Desenvolver e implantar uma aplicação simples em **Flask (Python)**, aplicando conceitos de **Infraestrutura de TI e DevOps**, com foco nas seguintes tecnologias:

- Flask (API REST)
- Docker (Containerização)
- Kubernetes (Orquestração)
- Terraform (Infraestrutura como Código)
- LocalStack (Simulação AWS)
- Postman (Testes de integração)

---

## 🧩 Estrutura do Projeto
infra-prova-pratica/
├─ api/
│ ├─ app.py
│ ├─ requirements.txt
│ └─ Dockerfile
├─ k8s/
│ ├─ deployment.yaml
│ └─ service.yaml
├─ terraform/
│ ├─ main.tf
│ ├─ variables.tf
│ └─ outputs.tf
└─ README.md

python
Copiar código

---

## ⚙️ API Flask

### 📄 Código principal (`api/app.py`)
```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.route("/")
def index():
    return jsonify({"message": "API de teste - Infraestrutura", "status": "ok"})

@app.route("/sum", methods=["POST"])
def soma():
    data = request.get_json() or {}
    a = data.get("a", 0)
    b = data.get("b", 0)
    s = float(a) + float(b)
    return jsonify({"a": a, "b": b, "sum": s})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
🔍 Teste local
bash
Copiar código
curl http://localhost:5000/
curl -X POST http://localhost:5000/sum -H "Content-Type: application/json" -d '{"a":3,"b":4.5}'
🐳 Docker
Arquivo: api/Dockerfile

dockerfile
Copiar código
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
Comandos principais:

bash
Copiar código
docker build -t infra-prova-api:latest .
docker run --rm -p 5000:5000 infra-prova-api:latest
☸️ Kubernetes
Arquivos:

k8s/deployment.yaml

k8s/service.yaml

Comandos de implantação:

bash
Copiar código
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods
kubectl get svc infra-prova-api-svc
minikube service infra-prova-api-svc --url
🧱 Terraform + LocalStack
Objetivo: Criar um bucket S3 simulado para armazenar artefatos.

Comandos executados:

bash
Copiar código
cd terraform
terraform init
terraform apply -auto-approve
terraform output
Testar upload:

bash
Copiar código
aws --endpoint-url=http://localhost:4566 s3 cp ../api/app.py s3://infra-prova-bucket-rodofo/app.py
🧪 Testes de Integração (Postman)
Método	Endpoint	Entrada (JSON)	Saída Esperada
GET	/	—	{"message":"API de teste - Infraestrutura","status":"ok"}
POST	/sum	{"a":3,"b":4.5}	{"a":3,"b":4.5,"sum":7.5}

✅ Resultados Obtidos
API Flask funcional e containerizada

Deploy em Kubernetes bem-sucedido

Bucket S3 criado via Terraform (LocalStack)

Testes de integração concluídos com sucesso

🧠 Conclusão
A atividade permitiu aplicar conceitos modernos de Infraestrutura como Código, Containerização e Orquestração, utilizando um fluxo de automação completo.
Com isso, foi possível demonstrar na prática a integração entre Flask, Docker, Kubernetes e Terraform, simulando um ambiente de DevOps completo.
