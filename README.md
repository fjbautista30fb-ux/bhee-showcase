# BHEE

A delivery app I am building for small towns in northern La Union, Philippines. Customers order from local food stores, local riders deliver, store owners manage their menu and orders, and an admin runs the platform. It is one web app (a PWA) with a separate set of screens for each role.

**Status: in development, not launched.** There are no real users yet. Everything in the screenshots is test data from a local build.

The source code is private. This repository only shows the project.

## Screens

### Customer (mobile)
| Pick a store | Browse the menu | Track an order |
|---|---|---|
| <img src="screenshots/customer-food.png" width="240"> | <img src="screenshots/customer-menu.png" width="240"> | <img src="screenshots/customer-order-detail.png" width="240"> |

The customer picks a delivery address, finds a store, adds dishes to a cart, and follows the order through each step until it arrives. After delivery the customer confirms receipt, can report a problem, rate the order, or order again.

### Store owner (mobile)
| Manage the menu | Review past orders |
|---|---|
| <img src="screenshots/seller-menu.png" width="240"> | <img src="screenshots/seller-history.png" width="240"> |

Store owners open and close the store, run a shift, and work through incoming orders in four stages: new, payment, preparing, and ready. They manage categories and dishes, turn items on and off, and see order history by day with the weekly commission.

### Rider (mobile)
| Duty and nearby orders | Earnings |
|---|---|
| <img src="screenshots/rider-home.png" width="240"> | <img src="screenshots/rider-earnings.png" width="240"> |

Riders go on duty, see orders waiting near them, and track earnings by day and week along with their rating.

### Admin (tablet)
| Stores | Commission |
|---|---|
| <img src="screenshots/admin-stores.png" width="380"> | <img src="screenshots/admin-commission.png" width="380"> |

The admin manages stores and riders, watches live orders, handles reported problems, and tracks the commission each store owes every week.

### Sign in
| Desktop | Mobile |
|---|---|
| <img src="screenshots/login-desktop.png" width="380"> | <img src="screenshots/login-mobile.png" width="200"> |

## How an order works
The customer pays first. An order moves through these steps: placed, accepted by the store and waiting for payment, preparing, ready for pickup, on the way, and delivered. The customer then confirms receipt.

## Designed but not built yet
- **Rider emergency handoff.** If a rider has a problem mid-order, such as a flat tire, the app would tell nearby riders so one of them can take over the order. If nobody accepts, it would alert the admin. The new rider would confirm receiving the food and the money, and the admin would watch the handoff. This is specified, and there is no working code for it.
- **More services.** Grocery, errands, and home services show on the customer home screen but do not work yet.
- **Rider reassignment** in general is part of the same design and is not built.

## Tech stack
Next.js 16, React 19, TypeScript, Tailwind CSS 4, shadcn/ui on Base UI, Supabase (Auth, Postgres, Row Level Security, realtime), Leaflet maps, web push notifications, and Vitest.

## How it is built
- One codebase with role-based routes for customer, rider, store, and admin.
- 42 database migrations, using Row Level Security.
- 20 Vitest test files.
- 102 commits so far.
- Planned as written specs with OpenSpec, then implemented with Claude Code. I review the design before the code is written.

## About
Built solo by Fernando Jose Bautista.

- LinkedIn: https://www.linkedin.com/in/fernando-jose-bautista-76825a446/
- GitHub: https://github.com/fjbautista30fb-ux
