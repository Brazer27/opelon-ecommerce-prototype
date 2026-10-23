# Struktur File — Opelon E-Commerce Prototype

Berikut struktur file lengkap. File fitur sebagian besar sengaja kosong sebagai placeholder; file konfigurasi dan dokumentasi berisi template awal.

```text
opelon-ecommerce-prototype/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.config.ts
│   │   │   └── env.config.ts
│   │   ├── controllers/
│   │   │   ├── admin/
│   │   │   │   ├── banner.controller.ts
│   │   │   │   ├── category.controller.ts
│   │   │   │   ├── customer.controller.ts
│   │   │   │   ├── dashboard.controller.ts
│   │   │   │   ├── inventory.controller.ts
│   │   │   │   ├── order.controller.ts
│   │   │   │   ├── product.controller.ts
│   │   │   │   ├── promotion.controller.ts
│   │   │   │   └── report.controller.ts
│   │   │   ├── address.controller.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── cart.controller.ts
│   │   │   ├── category.controller.ts
│   │   │   ├── customer.controller.ts
│   │   │   ├── order.controller.ts
│   │   │   └── product.controller.ts
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts
│   │   │   ├── error.middleware.ts
│   │   │   ├── not-found.middleware.ts
│   │   │   ├── role.middleware.ts
│   │   │   └── validate.middleware.ts
│   │   ├── repositories/
│   │   │   ├── address.repository.ts
│   │   │   ├── cart.repository.ts
│   │   │   ├── category.repository.ts
│   │   │   ├── inventory.repository.ts
│   │   │   ├── order.repository.ts
│   │   │   ├── product.repository.ts
│   │   │   └── user.repository.ts
│   │   ├── routes/
│   │   │   ├── admin/
│   │   │   │   ├── banner.routes.ts
│   │   │   │   ├── category.routes.ts
│   │   │   │   ├── customer.routes.ts
│   │   │   │   ├── dashboard.routes.ts
│   │   │   │   ├── inventory.routes.ts
│   │   │   │   ├── order.routes.ts
│   │   │   │   ├── product.routes.ts
│   │   │   │   ├── promotion.routes.ts
│   │   │   │   └── report.routes.ts
│   │   │   ├── address.routes.ts
│   │   │   ├── auth.routes.ts
│   │   │   ├── cart.routes.ts
│   │   │   ├── category.routes.ts
│   │   │   ├── customer.routes.ts
│   │   │   ├── index.routes.ts
│   │   │   ├── order.routes.ts
│   │   │   └── product.routes.ts
│   │   ├── services/
│   │   │   ├── admin/
│   │   │   │   ├── dashboard.service.ts
│   │   │   │   └── report.service.ts
│   │   │   ├── address.service.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── cart.service.ts
│   │   │   ├── category.service.ts
│   │   │   ├── customer.service.ts
│   │   │   ├── inventory.service.ts
│   │   │   ├── order.service.ts
│   │   │   └── product.service.ts
│   │   ├── tests/
│   │   │   ├── auth.test.ts
│   │   │   ├── order.test.ts
│   │   │   └── product.test.ts
│   │   ├── types/
│   │   │   ├── api.types.ts
│   │   │   ├── auth.types.ts
│   │   │   ├── domain.types.ts
│   │   │   └── express.d.ts
│   │   ├── utils/
│   │   │   ├── api-error.ts
│   │   │   ├── async-handler.ts
│   │   │   ├── order-number.ts
│   │   │   └── response.ts
│   │   ├── validators/
│   │   │   ├── address.validator.ts
│   │   │   ├── auth.validator.ts
│   │   │   ├── cart.validator.ts
│   │   │   ├── order.validator.ts
│   │   │   └── product.validator.ts
│   │   ├── app.ts
│   │   └── server.ts
│   ├── uploads/
│   │   └── .gitkeep
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
├── database/
│   ├── diagrams/
│   │   └── README.md
│   └── README.md
├── docs/
│   ├── reference/
│   │   ├── SDD.docx
│   │   └── SKPL_Opelon.docx
│   ├── API.md
│   ├── DEVELOPMENT.md
│   ├── PROJECT_SCOPE.md
│   └── README.md
├── frontend/
│   ├── public/
│   │   └── images/
│   │       └── .gitkeep
│   ├── src/
│   │   ├── assets/
│   │   │   ├── icons/
│   │   │   │   └── .gitkeep
│   │   │   ├── images/
│   │   │   │   └── .gitkeep
│   │   │   └── styles/
│   │   │       ├── _global.scss
│   │   │       ├── _reset.scss
│   │   │       ├── _variables.scss
│   │   │       └── main.scss
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── AdminSidebar.vue
│   │   │   │   ├── AdminTopbar.vue
│   │   │   │   ├── AppFooter.vue
│   │   │   │   └── AppHeader.vue
│   │   │   ├── order/
│   │   │   │   ├── OrderStatusBadge.vue
│   │   │   │   └── OrderSummary.vue
│   │   │   ├── product/
│   │   │   │   ├── ProductCard.vue
│   │   │   │   ├── ProductFilters.vue
│   │   │   │   ├── ProductGallery.vue
│   │   │   │   └── ProductGrid.vue
│   │   │   └── ui/
│   │   │       ├── AppBadge.vue
│   │   │       ├── AppButton.vue
│   │   │       ├── AppConfirmDialog.vue
│   │   │       ├── AppEmptyState.vue
│   │   │       ├── AppInput.vue
│   │   │       ├── AppModal.vue
│   │   │       ├── AppPagination.vue
│   │   │       ├── AppSelect.vue
│   │   │       └── AppSpinner.vue
│   │   ├── guards/
│   │   │   ├── auth.guard.ts
│   │   │   └── role.guard.ts
│   │   ├── layouts/
│   │   │   ├── AdminLayout.vue
│   │   │   ├── AuthLayout.vue
│   │   │   └── CustomerLayout.vue
│   │   ├── mocks/
│   │   │   ├── orders.mock.ts
│   │   │   └── products.mock.ts
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   │   ├── content/
│   │   │   │   │   ├── BannerManagementPage.vue
│   │   │   │   │   └── PromotionListPage.vue
│   │   │   │   ├── customers/
│   │   │   │   │   ├── CustomerDetailPage.vue
│   │   │   │   │   └── CustomerListPage.vue
│   │   │   │   ├── inventory/
│   │   │   │   │   └── InventoryPage.vue
│   │   │   │   ├── orders/
│   │   │   │   │   ├── OrderDetailPage.vue
│   │   │   │   │   └── OrderListPage.vue
│   │   │   │   ├── products/
│   │   │   │   │   ├── CategoryListPage.vue
│   │   │   │   │   ├── ProductFormPage.vue
│   │   │   │   │   ├── ProductListPage.vue
│   │   │   │   │   └── VariantManagementPage.vue
│   │   │   │   ├── reports/
│   │   │   │   │   └── SalesReportPage.vue
│   │   │   │   └── DashboardPage.vue
│   │   │   ├── auth/
│   │   │   │   ├── ForgotPasswordPage.vue
│   │   │   │   ├── LoginPage.vue
│   │   │   │   └── RegisterPage.vue
│   │   │   ├── customer/
│   │   │   │   ├── AddressBookPage.vue
│   │   │   │   ├── CartPage.vue
│   │   │   │   ├── CheckoutPage.vue
│   │   │   │   ├── CheckoutSuccessPage.vue
│   │   │   │   ├── OrderDetailPage.vue
│   │   │   │   ├── OrderHistoryPage.vue
│   │   │   │   └── ProfilePage.vue
│   │   │   └── public/
│   │   │       ├── CatalogPage.vue
│   │   │       ├── HomePage.vue
│   │   │       ├── NotFoundPage.vue
│   │   │       └── ProductDetailPage.vue
│   │   ├── router/
│   │   │   ├── index.ts
│   │   │   └── routes.ts
│   │   ├── services/
│   │   │   ├── address.service.ts
│   │   │   ├── admin.service.ts
│   │   │   ├── api.service.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── cart.service.ts
│   │   │   ├── category.service.ts
│   │   │   ├── customer.service.ts
│   │   │   ├── order.service.ts
│   │   │   └── product.service.ts
│   │   ├── stores/
│   │   │   ├── auth.store.ts
│   │   │   ├── cart.store.ts
│   │   │   └── product.store.ts
│   │   ├── types/
│   │   │   ├── address.types.ts
│   │   │   ├── api.types.ts
│   │   │   ├── auth.types.ts
│   │   │   ├── cart.types.ts
│   │   │   ├── category.types.ts
│   │   │   ├── order.types.ts
│   │   │   ├── product.types.ts
│   │   │   └── user.types.ts
│   │   ├── utils/
│   │   │   ├── constants.ts
│   │   │   ├── format-currency.ts
│   │   │   ├── format-date.ts
│   │   │   └── validators.ts
│   │   ├── App.vue
│   │   └── main.ts
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.app.json
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   └── vite.config.ts
├── .editorconfig
├── .gitattributes
├── .gitignore
└── README.md
```
