# Entidades

### Customer

```csharp
public class Customer
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Phone { get; set; } = string.Empty;
    public string Role { get; set; } = "User";
    public DateTime BirthDate { get; set; }

    public List<Loan> Loans { get; set; } = [];
    public List<LoanRequest> LoanRequests { get; set; } = [];
}
```


---

### Loan

```csharp
public class Loan
{
    public int Id { get; set; }
    public DateTime AprovedDate { get; set; }
    public decimal Amount { get; set; }
    public decimal InterestRate { get; set; }
    public string LoanType { get; set; } = string.Empty;

    public int CustomerId { get; set; }
    public int LoanRequestId { get; set; }
    public Customer Customer { get; set; } = null!;
    public LoanRequest LoanRequest { get; set; } = null!;
    public List<Installment> Installments { get; set; } = [];
}
```

---

### Installment

```csharp
public class Installment
{
    public int Id { get; set; }
    public decimal TotalAmount { get; set; }
    public decimal PrincipalAmount { get; set; }
    public decimal InterestAmount { get; set; }
    public DateTime DueDate { get; set; }
    public string Status { get; set; } = string.Empty;

    public int LoanId { get; set; }
    public Loan Loan { get; set; } = null!;
    public Payment Payment{ get; set; } = null!;
}
```

---

### Payment

```csharp
public class Payment
{
    public int Id { get; set; }
    public decimal Amount { get; set; }
    public DateTime PaymentDate { get; set; }
    public string Status { get; set; } = null!;

    public int InstallmentId { get; set; }
    public Installment Installment { get; set; } = null!;
}
```

---

### LoanRequest

```csharp
public class LoanRequest
{
    public int Id { get; set; }
    public string LoanType { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public string Status { get; set; } = "Pending"; // Pending, Approved, Rejected
    public string RejectionReason { get; set; } = null!;

    public int CustomerId { get; set; }
    public int TermInterestRateId { get; set; }
    public Customer Customer { get; set; } = null!;
    public TermInterestRate TermInterestRate { get; set; } = null!;
    public Loan Loan { get; set; } = null!;
}
```

---

### TermInterestRate

```csharp
public class TermInterestRate
{
    public int Id { get; set; }
    public ushort Months { get; set; }
    public decimal Interest {  get; set; }

    public List<LoanRequest> LoanRequests { get; set; } = [];
}
```

---

# Endpoints

### 1. Plazo y Tasa de Interés

***[GET] `/api/terms`***

Obtener todos los plazos y tasas de interés.



---

### 2. Simulador de Cuota

***`[POST] /api/loans/simulate`***

Simular el importe de una cuota mensual.
Body:

```json
{
  "amount": 10000,
  "term": 12
}
```



---

### 3. Solicitud de Préstamo

***`[POST] /api/loan-requests`***

Crear una solicitud de préstamo.
Body:

```json
{
  "loanType": "Personal",
  "amount": 10000,
  "termId": 1,
  "customerId": 123
}
```

***`[GET] /api/loan-requests`***

Listar todas las solicitudes de préstamo.

***`[GET] /api/loan-requests/{id}`***

Obtener los detalles de una solicitud específica.



---

### 4. Aprobación/Rechazo de Solicitudes

***`[POST] /api/loan-requests/{id}/approve`***

Aprobar una solicitud de préstamo.
Body (opcional):

```json
{
  "approvalDate": "2024-12-01"
}
```

***`[POST] /api/loan-requests/{id}/reject`***

Rechazar una solicitud de préstamo.
Body:

```json
{
  "rejectionReason": "El cliente no cumple con los requisitos."
}
```


---

### 5. Consulta de Detalles de un Préstamo

***`[GET] /api/loans/{id}`***

Obtener los detalles de un préstamo aprobado.



---

### 6. Pago de Cuotas

***`[POST] /api/payments`***

Registrar un pago de una o más cuotas.
Body:

```json
{
  "loanId": 1,
  "installments": [1, 2],
  "amount": 500
}
```


---

### 7. Listado de Cuotas

***`[GET] /api/loans/{id}/installments`***

Listar cuotas de un préstamo con filtros opcionales:
Query Parameters:

_status = pending (cuotas pendientes)._

_status = paid (cuotas pagadas)._

_status = all (todas las cuotas)._

---

### 8. Listado de Cuotas Atrasadas

***`[GET] /api/installments/overdue`***

Listar todas las cuotas atrasadas.

- *Query Parameters (opcional):*
	*customerId=123 (para un cliente específico).*

