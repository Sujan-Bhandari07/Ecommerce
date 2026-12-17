<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,6,20&height=140&section=header&animation=fadeIn" alt="Header wave"/>

<img src="./frontend/src/assets/fassets/logo.png" alt="Forever logo" width="240" />

<br/>

<a href="https://ecommerce-frontend-tpyf.onrender.com/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=46E3B7&center=true&vCenter=true&width=720&height=45&lines=Shop+with+ease.+Manage+with+control.;A+storefront+for+customers;An+admin+panel+for+the+shop+owner;Express+%2B+MongoDB+%2B+Cloudinary" alt="Typing animation"/>
</a>

<br/>

An e-commerce web app where customers browse and order products, and the shop owner manages the catalog and order fulfillment from an admin panel.

<br />

![Status](https://img.shields.io/badge/status-live%20on%20Render-10B981?style=for-the-badge&logo=render&logoColor=white)

<br />

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Forever-46E3B7?style=for-the-badge&logo=googlechrome&logoColor=black)](https://ecommerce-frontend-tpyf.onrender.com/)

<br />

![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

<br />

[About](#about) · [Live Links](#live-links) · [Features](#features) · [Tech Stack](#tech-stack) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Deployment](#deployment) · [Roadmap](#roadmap)

</div>

---

> [!TIP]
> **Live.** Forever is deployed on Render: **[ecommerce-frontend-tpyf.onrender.com](https://ecommerce-frontend-tpyf.onrender.com/)**
>
> <!-- VERIFY: Render free-tier services can take a short while to wake after inactivity. Remove this note if you use a paid plan. -->
> On Render's free tier, the first request after a period of inactivity may be slow while the service wakes up.

## About

Forever is an e-commerce website with two sides: a storefront where customers place orders, and an admin panel where the shop owner manages products and tracks each order through fulfillment.

The backend is a single Express server backed by MongoDB, with product images stored on Cloudinary.

## Live Links

| App | URL |
| --- | --- |
| **Storefront** | [ecommerce-frontend-tpyf.onrender.com](https://ecommerce-frontend-tpyf.onrender.com/) |
| **Admin panel** | <!-- VERIFY: add admin URL --> _add URL_ |
| **API** | <!-- VERIFY: add backend URL --> _add URL_ |

## Features

### For customers

<table>
  <tr>
    <td width="30%"><img src="https://img.shields.io/badge/-Browse%20Products-0EA5E9?style=flat-square&logo=shopify&logoColor=white" alt="Browse products"/></td>
    <td>View the shop's product catalog</td>
  </tr>
  <tr>
    <td><img src="https://img.shields.io/badge/-Place%20Orders-0EA5E9?style=flat-square&logo=shopware&logoColor=white" alt="Place orders"/></td>
    <td>Order products from the storefront</td>
  </tr>
</table>

### For the admin / shop owner

<table>
  <tr>
    <td width="30%"><img src="https://img.shields.io/badge/-Add%20Products-16A34A?style=flat-square&logo=cloudinary&logoColor=white" alt="Add products"/></td>
    <td>Create products with images uploaded to Cloudinary</td>
  </tr>
  <tr>
    <td><img src="https://img.shields.io/badge/-Edit%20Products-F59E0B?style=flat-square&logo=pencil&logoColor=white" alt="Edit products"/></td>
    <td>Update product details</td>
  </tr>
  <tr>
    <td><img src="https://img.shields.io/badge/-Delete%20Products-DC2626?style=flat-square&logo=trash&logoColor=white" alt="Delete products"/></td>
    <td>Remove products from the catalog</td>
  </tr>
  <tr>
    <td><img src="https://img.shields.io/badge/-Manage%20Orders-8B5CF6?style=flat-square&logo=dhl&logoColor=white" alt="Manage orders"/></td>
    <td>Update order status: <b>Packaging</b>, <b>Shipped</b>, <b>Delivered</b></td>
  </tr>
</table>

<!-- VERIFY: add features that actually exist (cart, authentication, payments, search, etc.) and remove any that don't. -->

## Tech Stack

<table>
  <tr>
    <td><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=nodejs,express&theme=dark" alt="Node.js, Express"/></td>
  </tr>
  <tr>
    <td><b>Database</b></td>
    <td><img src="https://skillicons.dev/icons?i=mongodb&theme=dark" alt="MongoDB"/></td>
  </tr>
  <tr>
    <td><b>Media</b></td>
    <td><img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" alt="Cloudinary" height="48"/></td>
  </tr>
  <tr>
    <td><b>Hosting</b></td>
    <td><img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Render" height="48"/></td>
  </tr>
</table>

<!-- VERIFY: add your frontend framework, styling library, auth, and payment provider if used. -->

## Architecture

Forever is a monolithic application with a single Express server.

```mermaid
flowchart LR
    Customer["Customer Storefront"]
    Admin["Admin Panel"]

    subgraph Server["Express Server (Render)"]
        API["REST API"]
    end

    Mongo[("MongoDB")]
    Cloud["Cloudinary"]

    Customer -->|"HTTP"| API
    Admin -->|"HTTP"| API
    API --> Mongo
    API --> Cloud
```

<!-- VERIFY: confirm the storefront and admin panel are separate apps that both call the same API. -->

## Project Structure

```text
forever/
├── frontend/      # Customer storefront
├── admin/         # Admin panel
├── backend/       # Express API
├── assets/        # Logo and static README assets
└── README.md
```

<!-- VERIFY: replace with the actual folder names and layout of the repository. -->

## Getting Started

### Prerequisites

- Node.js and npm
- A MongoDB database (local or hosted)
- A Cloudinary account

### Installation

```bash
git clone <your-repository-url>
cd forever
npm install
```

<!-- VERIFY: if each folder has its own package.json, run npm install in each one. -->

### Configuration

<!-- VERIFY: document the real environment files and variables (e.g. from .env.example). None are listed here to avoid inaccuracies. -->

Create the required environment files for MongoDB and Cloudinary, as described in the repository's example env files. Never commit secrets.

### Run locally

```bash
npm run dev
```

<!-- VERIFY: replace with the exact scripts defined in each package.json (backend, frontend, and admin may start separately). -->

## Deployment

Forever is deployed on [Render](https://render.com/).

1. Provision a MongoDB database (for example, MongoDB Atlas).
2. Create a Render service for each app (backend, storefront, admin) pointing at this repository and the matching folder.
3. Set the build and start commands for each service.
4. Add production environment variables in Render's dashboard, including MongoDB and Cloudinary credentials.
5. Point the storefront and admin apps at the deployed API URL.

<!-- VERIFY: confirm service types (Web Service vs Static Site), build/start commands, root directories, and any CORS settings required between frontends and the API. -->

## Roadmap

- [x] Product browsing and ordering
- [x] Admin product management (add, edit, delete)
- [x] Order status updates (Packaging, Shipped, Delivered)
- [x] Deployment on Render
- [ ] Testing and CI/CD
- [ ] Monitoring and analytics

<!-- VERIFY: adjust checkmarks and planned items to match reality. -->

## License

A license has not yet been specified for this project.

<!-- VERIFY: if a LICENSE file exists in the repository, replace this section with its name and a link. -->

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=4000&pause=1500&color=94A3B8&center=true&vCenter=true&width=480&height=30&lines=Forever+%C2%B7+Shop+with+ease.+Manage+with+control.;Storefront+%2B+Admin+Panel" alt="Footer"/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,6,20&height=110&section=footer" alt="Footer wave"/>

</div>
