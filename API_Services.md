## MS Autenticação
### Login
**Endpoint**: POST `/login`

**Requisição**
```json
{
  "login": "string",
  "senha": "number"
}
```
**Resposta**

**Sucesso**: 200
```json
{
  "access_token": "string",
  "token_type": "string",
  "tipo": "enum(CLIENTE, FUNCIONARIO)",
  "usuario": {
    "codigo": "string",
    "cpf": "string",
    "email": "string",
    "nome": "string",
    "saldo_milhas": "number",
    "endereco": {
      "cep": "string",
      "uf": "string",
      "cidade": "string",
      "bairro": "string",
      "rua": "string",
      "numero": "string",
      "complemento": "string"
    }
  }
}
```
**Falha**: 
- 401
  - Email e/ou senha incorretos
### Logout
**Endpoint**: POST `/logout`

**Authorization**: `bearer token`

**Requisição**
```json
{
  "login": "string"
}
```
**Resposta**

**Sucesso**: 200
```json
{
  "login": "string"
}
```
## MS Cliente
### Autocadastro
**Endpoint**: POST `/clientes`

**Requisição**
```json
{
  "cpf": "string",
  "email": "string",
  "nome": "string",
  "endereco": {
    "cep": "string",
    "uf": "string",
    "cidade": "string",
    "bairro": "string",
    "rua": "string",
    "numero": "string",
    "complemento": "string"
  }
}
```
**Resposta**

**Sucesso**: 201
```json
{
  "codigo": "string",
  "cpf": "string",
  "email": "string",
  "nome": "string",
  "saldo_milhas": "number",
  "endereco": {
    "cep": "string",
    "uf": "string",
    "cidade": "string",
    "bairro": "string",
    "rua": "string",
    "numero": "string",
    "complemento": "string"
  }
}
```
**Falha**: 
- 409
  - Usuário duplicado (cpf e/ou email)
### Listar Clientes
**Endpoint**: GET `/clientes`

**Authorization**: `bearer token`

**Resposta**
```json
[
  {
    "codigo": "string",
    "cpf": "string",
    "email": "string",
    "nome": "string",
    "saldo_milhas": "number",
    "endereco": {
      "cep": "string",
      "uf": "string",
      "cidade": "string",
      "bairro": "string",
      "rua": "string",
      "numero": "string",
      "complemento": "string"
    }
  },
  ...
]
```
### Dados cliente
**Endpoint**: GET `/clientes/{codigo_cliente}`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_cliente": "number"

**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "string",
  "cpf": "string",
  "email": "string",
  "nome": "string",
  "saldo_milhas": "number",
  "endereco": {
    "cep": "string",
    "uf": "string",
    "cidade": "string",
    "bairro": "string",
    "rua": "string",
    "numero": "string",
    "complemento": "string"
  }
}
```

**Falha**: 
- 401
  - Usuário ainda não está logado
  - Token JWT inválido
- 404
  - Código de usuário inexistente
### Listar reservas
**Endpoint**: GET `/clientes/{codigo_cliente}/reservas`

**Authorization**: `bearer toker`

**Parâmetros**
- (Path) "codigo_cliente": "number"

**Resposta**

**Sucesso**: 200
```json
[
	{
	  "codigo": "string",
	  "data": "string",
	  "estado": "enum(CRIADA, CHECKIN, NAO_REALIZADA, CANCELADA, CANCELADA_VOO, EMBARCADA, REALIZADA)",
	  "codigo_cliente": "number",
	  "valor": "number",
	  "milhas_utilizadas": "number",
	  "quantidade_poltronas": "number",
	  "voo": {
	    "codigo": "number",
		"estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)",
	    "aeroporto_origem": {
	      "codigo": "string"
	    },
	    "aeroporto_destino": {
	      "codigo": "string"
	    } 
	  }
	},
	...
]
```

### Comprar milhas
**Endpoint**: PUT `/clientes/{codigo_cliente}/milhas`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_cliente": "number"

**Requisição**
```json
{
  "quantidade": "number"
}
```
**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "number",
  "saldo_milhas": "number"
}
```
### Extrato milhas
**Endpoint**: GET `/clientes/{codigo_cliente}/milhas`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_cliente": "number"

**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "number",
  "saldo_milhas": "number",
  "transacoes": [
    {
      "data": "date",
      "reserva": "number | empty",
      "quantidade_milhas": "number",
      "valor": "number",
      "descricao": "string",
      "tipo": "enum(ENTRADA, SAIDA)"
    },
    ...
  ]
}
```
## MS Voos
### Buscar voos (cliente)
**Endpoint**: GET `/voos`

**Authorization**: `bearer token`

**Parâmetros**
- "data": "string"
- "origem": "string"
- "destino": "string"

**Resposta**

**Sucesso**: 200
```json
{
  "origem": "string",
  "destino": "string",
  "data": "string",
  "voos": [
    {
      "codigo": "number",
      "data": "string",
      "aeroporto_origem": {
        "codigo": "string"
      },
      "aeroporto_destino": {
        "codigo": "string"
      }
    },
    ...
  ]
}
```
### Buscar voos (funcionário)
**Endpoint**: GET `/voos`

**Authorization**: `bearer token`

**Parâmetros**
- "inicio": "string"
- "fim": "string"

**Resposta**

**Sucesso**: 200
```json
{
  "inicio": "string",
  "fim": "string",
  "voos": [
    {
      "codigo": "number",
      "data": "string",
      "aeroporto_origem": {
        "codigo": "string"
      },
      "aeroporto_destino": {
        "codigo": "string"
      }
    },
    ...
  ]
}
```
### Dados voo
**Endpoint**: GET `/voos/{codigo_voo}`

**Authorization**: `bearer token`

**Parâmetro**
- (Path) "codigo_voo": "number"

**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "number",
  "data": "string",
  "valor_passagem": "number",
  "quantidade_poltronas_total": "number",
  "quantidade_poltronas_ocupadas": "number",
  "estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)",
  "aeroporto_origem": {
    "codigo": "string"
  },
  "aeroporto_destino": {
    "codigo": "string"
  } 
}
```
**Falha**
- 404
  - Voo inexistente
### Inserir voo
**Endpoint**: POST `/voos`

**Authorization**: `bearer token`

**Requisição**
```json
{
  "data": "string",
  "valor_passagem": "number",
  "quantidade_poltronas_total": "number",
  "quantidade_poltronas_ocupadas": "number",
  "aeroporto_origem": {
    "codigo": "string"
  },
  "aeroporto_destino": {
    "codigo": "string"
  } 
}
```
**Resposta**

**Sucesso**: 201
```json
{
  "codigo": "number",
  "data": "string",
  "valor_passagem": "number",
  "quantidade_poltronas_total": "number",
  "quantidade_poltronas_ocupadas": "number",
  "estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)",
  "aeroporto_origem": {
    "codigo": "string"
  },
  "aeroporto_destino": {
    "codigo": "string"
  } 
}
```
### Alternar estado
**Endpoint**: PATCH `/voos/{codigo_voo}/estado`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_voo": "string"

**Requisição**
```json
{
  "estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)"
}
```
**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "number",
  "data": "string",
  "valor_passagem": "number",
  "quantidade_poltronas_total": "number",
  "quantidade_poltronas_ocupadas": "number",
  "estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)",
  "aeroporto_origem": {
    "codigo": "string"
  },
  "aeroporto_destino": {
    "codigo": "string"
  } 
}
```
**Falha**:
- 400
  - Troca ilegal de um estado para outro
### Listar aeroportos
**Endpoint**: GET `/aeroportos`

**Authorization**: `bearer token`

**Resposta**

**Sucesso**: 200
```json
[
  {
    "codigo": "string",
    "nome": "string",
    "cidade": "string",
    "uf": "string"
  }
]
```

## MS Reserva
### Efetuar reserva
**Endpoint**: POST `/reservas`

**Authorization**: `bearer token`

**Requisição**
```json
{
  "valor": "number",
  "milhas_utilizadas": "number",
  "quantidade_poltronas": "number",
  "codigo_cliente": "number",
  "codigo_voo": "number"
}
```
**Resposta**

**Sucesso**: 201
```json
{
  "codigo": "string",
  "data": "string",
  "estado": "enum(CRIADA, CHECKIN, NAO_REALIZADA, CANCELADA, CANCELADA_VOO, EMBARCADA, REALIZADA)",
  "codigo_cliente": "number",
  "voo": {
    "codigo": "number",
	"estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)",
    "aeroporto_origem": {
      "codigo": "string"
    },
    "aeroporto_destino": {
      "codigo": "string"
    } 
  }
}
```
**Falha**
- 404
  - Voo inexistente
- 400
  - Milhas insuficientes
- 409
  - Quantidade de poltronas indisponível no voo
### Cancelar reserva
**Endpoint**: DELETE `/reservas/{codigo_reserva}`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_reserva": "string"

**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "string",
  "estado": "enum(CRIADA, CHECKIN, NAO_REALIZADA, CANCELADA, CANCELADA_VOO, EMBARCADA, REALIZADA)",
  "codigo_cliente": "number"
}
```
**Falha**:
- 400
  - Uma reserva só pode ser cancelada nos estados "CRIADA" ou "CHECKIN"
### Consultar reserva
**Endpoint**: GET `/reservas/{codigo_reserva}`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_reserva": "string"

**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "string",
  "data": "string",
  "estado": "enum(CRIADA, CHECKIN, NAO_REALIZADA, CANCELADA, CANCELADA_VOO, EMBARCADA, REALIZADA)",
  "codigo_cliente": "number",
  "valor": "number",
  "milhas_utilizadas": "number",
  "quantidade_poltronas": "number",
  "voo": {
    "codigo": "number",
	"estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)",
    "aeroporto_origem": {
      "codigo": "string"
    },
    "aeroporto_destino": {
      "codigo": "string"
    } 
  }
}
```
**Falha**:
- 404
  - Reserva inexistente
### Alternar estado
**Endpoint**: PATCH `/reservas/{codigo_reserva}/estado`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_reserva": "string"
**Requisição**
```json
{
  "estado": "enum(CRIADA, CHECKIN, NAO_REALIZADA, CANCELADA, CANCELADA_VOO, EMBARCADA, REALIZADA)"
}
```
**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "string",
  "data": "string",
  "estado": "enum(CRIADA, CHECKIN, NAO_REALIZADA, CANCELADA, CANCELADA_VOO, EMBARCADA, REALIZADA)",
  "codigo_cliente": "number",
  "valor": "number",
  "milhas_utilizadas": "number",
  "quantidade_poltronas": "number",
  "voo": {
    "codigo": "number",
	"estado": "enum(CONFIRMADO, REALIZADO, CANCELADO)",
    "aeroporto_origem": {
      "codigo": "string"
    },
    "aeroporto_destino": {
      "codigo": "string"
    } 
  }
}
```
**Falha**:
- 400
  - Troca ilegal de um estado para outro
## MS Funcionário
### Listar funcionários
**Endpoint**: GET `/funcionarios`

**Authorization**: `bearer token`

**Resposta**
```json
[
  {
    "codigo": "number",
    "tipo": "enum(CLIENTE, FUNCIONARIO)",
    "nome": "string",
    "cpf": "string",
    "email": "string",
    "telefone": "string"
  },
  ...
]
```

### Dados funcionário
**Endpoint**: GET `/funcionarios/{codigo_funcionario}`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_funcionario": "number"

**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "number",
  "nome": "string",
  "cpf": "string",
  "email": "string",
  "telefone": "string"
}
```
### Inserir funcionário
**Endpoint**: POST `/funcionarios`

**Authorization**: `bearer token`

**Requisição**
```json
{
  "nome": "string",
  "cpf": "string",
  "email": "string",
  "telefone": "string",
  "senha": "string"
}
```
**Resposta**

**Sucesso**: 201
```json
{
  "codigo": "number",
  "nome": "string",
  "cpf": "string",
  "email": "string",
  "telefone": "string"
}
```
**Falha**:
- 409:
  - CPF ou email já cadastrado
### Editar funcionário
**Endpoint**: PUT `/funcionarios/{codigo_funcionario}`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_funcionario": "number"

**Requisição**
```json
{
  "nome": "string",
  "email": "string",
  "telefone": "string",
  "senha": "string"
}
```
**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "number",
  "nome": "string",
  "cpf": "string",
  "email": "string",
  "telefone": "string"
}
```
### Remover funcionário
**Endpoint**: DELETE `/funcionarios/{codigo_funcionario}`

**Authorization**: `bearer token`

**Parâmetros**
- (Path) "codigo_funcionario": "number"

**Resposta**

**Sucesso**: 200
```json
{
  "codigo": "number",
  "nome": "string",
  "cpf": "string",
  "email": "string",
  "telefone": "string"
}
```