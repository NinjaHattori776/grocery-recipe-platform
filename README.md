# 🛒 Online Grocery & Recipe Platform — UML Class Design

A **UML class diagram** modelling the core architecture of an online grocery and recipe platform. The system allows customers to browse and order groceries, view recipes linked to those groceries, process payments, and receive receipts — with a backend engineer managing system operations and publishers uploading content.

---

## 📋 Project Overview

The platform bridges grocery shopping with recipe discovery — customers can order ingredients directly from recipes, with a full payment processing pipeline and receipt generation. The system is secured by an authentication layer and managed operationally by a backend engineer.

---

## 🏗️ Class Design

| Class | Role | Key Relationships |
|-------|------|-------------------|
| `Customer` | End user of the platform | Orders groceries, views recipes, makes payments |
| `Authentication` | Security layer | Authenticates customer sessions |
| `Groceries` | Product catalogue | Ordered by customers, linked to recipes |
| `Recipe` | Content entity | Linked to groceries — enables ingredient-based ordering |
| `Publisher` | Content creator | Uploads recipes to the platform |
| `Payment` | Transaction entity | Handles customer payment submission |
| `PaymentProcessor` | Payment gateway | Processes payment transactions |
| `Receipt` | Transaction record | Generated after successful payment |
| `System` | Platform core | Operated and maintained by the backend engineer |
| `BackEnd Engineer` | System operator | Manages and operates the system |

---

## 🔗 Key Relationships

| Relationship | Description |
|-------------|-------------|
| `Customer` → orders → `Groceries` | Customer places grocery orders |
| `Customer` → view → `Recipe` | Customer browses recipes |
| `Customer` → makes → `Payment` | Customer initiates payment |
| `Publisher` → Uploads → `Recipe` | Publisher adds recipe content |
| `Payment` → generates → `Receipt` | Payment produces a receipt |
| `PaymentProcessor` → processes → `Payment` | Gateway handles the transaction |
| `BackEnd Engineer` → operates → `System` | Engineer manages platform |
| `Authentication` → authenticates → `Customer` | Login/session management |

---

## 📁 Project Structure

```
grocery-recipe-platform/
├── README.md
├── .gitignore
└── docs/
    └── diagrams/
        ├── class-diagram.svg              # Class diagram (open in browser)
        └── grocery-recipe-platform.vpp    # Visual Paradigm source file
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| [Visual Paradigm](https://www.visual-paradigm.com/) | UML class diagram design |
| UML 2.x | Industry-standard modelling language |
| SVG | Exported diagram — viewable in any browser |

---

## 🚀 How to View

- **SVG** — open `docs/diagrams/class-diagram.svg` directly in any browser
- **VPP source** — open in [Visual Paradigm](https://www.visual-paradigm.com/) (free Community Edition)

---

## 💡 Design Highlights

- **Separation of concerns** — `Payment` and `PaymentProcessor` are decoupled, allowing different payment gateway integrations
- **Content pipeline** — `Publisher` → `Recipe` → `Groceries` → `Customer` enables recipe-driven shopping
- **Security first** — `Authentication` is a standalone class, not baked into `Customer`
- **Receipt as entity** — receipts are generated objects, supporting order history and dispute resolution

---

## 👤 Author

**Hashir Tariq** — Software Engineering / System Design  
*Created: March 2022*

---

## 📄 License

MIT License — Open for educational and portfolio reference.
