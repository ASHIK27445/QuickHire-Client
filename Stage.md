ঠিক আছে। নিচেরটা হলো তোমার চাওয়া design-এর **end-to-end reference implementation**: `paymentType` থাকবে `OrderPayment`-এ, `splitPayments` থাকবে না, `paymentData` হবে array, এবং প্রতিটি cash ভাগ confirm হলেই save হবে—তাই refresh-এর পর progress ফেরত আনা যাবে।

এটা এখনকার code-এর বর্ণনা নয়; প্রস্তাবিত পরিবর্তন। Existing order authorization, item lookup, tax/discount calculation ইত্যাদি রেখে **payment flow-এর অংশগুলো** বদলাতে হবে।

## Flow-এর সারাংশ

- **FULL:** প্রথম ও একমাত্র API call-এ order + একটি payment row save হবে।
- **SPLIT:** প্রথম ব্যক্তির cash confirm-এ order + প্রথম payment row save হবে। পরের প্রত্যেকের confirm-এ existing order-এ নতুন payment row যোগ হবে।
- Frontend payment row save হওয়ার response না পাওয়া পর্যন্ত পরের ব্যক্তির ধাপে যাবে না।
- Refresh হলে frontend server থেকে order ও `payments` load করে completed shares দেখে resume করবে।

বর্তমানে `CashBillModal.tsx`-এ শেষ ব্যক্তির আগে payment-গুলো শুধু frontend state-এ জমা হয়। সেটি বদলে প্রতিটি ব্যক্তির confirm-এর পর API call করতে হবে।

## 1. Database schema

`paymentType` `Order` থেকে সরবে। `OrderPayment`-এ string হিসেবে থাকবে—enum নয়। Resume-এর জন্য `splitCount` এবং প্রতিটি ভাগের position-এর জন্য `splitIndex` রাখছি:

```prisma
model Order {
  id            Int      @id @default(autoincrement())
  branchId      String   @map("branch_id")
  orderNumber   String   @unique
  subtotal      Decimal  @db.Decimal(10, 2)
  discount      Decimal  @default(0) @db.Decimal(10, 2)
  tax           Decimal  @default(0) @db.Decimal(10, 2)
  tip           Decimal  @default(0) @db.Decimal(10, 2)
  total         Decimal  @db.Decimal(10, 2)
  status        OrderStatus @default(PREPARING)
  paymentStatus String   @default("DUE")
  splitCount    Int?     @map("split_count")

  payments OrderPayment[]
  branch   Branch @relation(fields: [branchId], references: [branchId])

  @@map("orders")
}

model OrderPayment {
  id             Int      @id @default(autoincrement())
  orderId        Int
  order          Order    @relation(fields: [orderId], references: [id])

  paymentType    String   @map("payment_type") // "FULL" বা "SPLIT"
  splitIndex     Int?     @map("split_index")
  status         String
  totalAmount    Decimal  @db.Decimal(10, 2)
  dueAmount      Decimal? @db.Decimal(10, 2)
  givenAmount    Decimal? @db.Decimal(10, 2)
  changeAmount   Decimal? @db.Decimal(10, 2)
  paymentMethod  String
  currency       String?
  paidAt         DateTime?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  @@unique([orderId, splitIndex])
  @@index([orderId])
  @@index([status])
  @@map("order_payments")
}
```

তোমার বর্তমান schema-তে `Order`-এর অন্যান্য relation/fields—যেমন `items`, `table`, `device`—আগের মতোই থাকবে; শুধু `paymentType` সরবে। `OrderPayment`-এ আগে থেকেই থাকা processor/reference fields-ও রাখতে হবে—উপরের schema-তে সংক্ষিপ্ত রাখার জন্য দেখাইনি। বর্তমান models দেখতে `schema (1).prisma`।

`splitCount` `Order`-এ থাকলেও `paymentType` সেখানে নেই। Refresh-এর পরে “কয়জনের মধ্যে ভাগ” তা জানার জন্য এই count দরকার। `splitIndex`-এর unique constraint একই ভাগ retry হয়ে দ্বিতীয়বার save হওয়া আটকায়।

## 2. Frontend types

বর্তমানে frontend-এর `bill.types.ts`-এ `splitPayments` আছে এবং `paymentData?: any`। সেগুলোর বদলে type নির্দিষ্ট করে `paymentData` array করা যায়:

```ts
export type PaymentType = "FULL" | "SPLIT";

export interface PaymentData {
  paymentType: PaymentType;
  paymentMethod: string;
  amount: number;
  givenAmount: number;
  changeAmount: number;
  status?: string;
  splitIndex?: number; // SPLIT-এ 1, 2, 3...
}

export interface OrderData {
  customerDetails: {
    name: string;
    phone: string;
    guests: number;
  };

  orderStatus?: string;
  paymentStatus?: string;
  orderNumber?: string;
  splitCount?: number;

  bills: {
    total: number;
    tax: number;
    totalWithTax: number;
    discount: number;
    tip: number;
  };

  items: OrderItem[];
  table?: number;
  date?: string;
  branchId?: string | null;

  // সব payment entry এখানে
  paymentData: PaymentData[];
}
```

`paymentType` আর top-level field নয়; প্রতিটি payment entry-তে থাকবে। `splitPayments` বাদ যাবে। আগের `PaymentDetails` modal type cash input-এর জন্য চলতে পারে:

```ts
export interface PaymentDetails {
  method: string;
  givenCash?: number;
  change?: number;
  tipAmount?: number;
  discountAmount?: number;
  orderNumber?: string;
}
```

## 3. Request JSON

### FULL: একটি payment entry

```json
{
  "customerDetails": {
    "name": "Rahim",
    "phone": "01700000000",
    "guests": 1
  },
  "paymentStatus": "paid",
  "paymentData": [
    {
      "paymentType": "FULL",
      "paymentMethod": "cash",
      "amount": 100,
      "givenAmount": 120,
      "changeAmount": 20,
      "status": "paid"
    }
  ],
  "bills": {
    "total": 100,
    "tax": 0,
    "totalWithTax": 100,
    "discount": 0,
    "tip": 0
  },
  "items": [
    {
      "dishID": 12,
      "name": "Meal",
      "quantity": 2,
      "price": 50
    }
  ],
  "table": 7
}
```

### SPLIT: প্রথম ব্যক্তির payment-সহ order create

ধরি total `100`, split count `2`; প্রথম ব্যক্তি `50` দিল। এই প্রথম POST-এ order এবং প্রথম payment একসাথে save হবে:

```json
{
  "customerDetails": {
    "name": "Rahim",
    "phone": "01700000000",
    "guests": 2
  },
  "splitCount": 2,
  "paymentData": [
    {
      "paymentType": "SPLIT",
      "splitIndex": 1,
      "paymentMethod": "cash",
      "amount": 50,
      "givenAmount": 50,
      "changeAmount": 0,
      "status": "paid"
    }
  ],
  "bills": {
    "total": 100,
    "tax": 0,
    "totalWithTax": 100,
    "discount": 0,
    "tip": 0
  },
  "items": [
    {
      "dishID": 12,
      "name": "Meal",
      "quantity": 2,
      "price": 50
    }
  ],
  "table": 7
}
```

### SPLIT: দ্বিতীয় ব্যক্তির payment

দ্বিতীয় ব্যক্তির জন্য নতুন order নয়—existing order-এ payment যোগ হবে:

```http
POST /order/501/payments
```

```json
{
  "paymentData": [
    {
      "paymentType": "SPLIT",
      "splitIndex": 2,
      "paymentMethod": "cash",
      "amount": 50,
      "givenAmount": 50,
      "changeAmount": 0,
      "status": "paid"
    }
  ]
}
```

Incremental flow-তে প্রতিটি API call-এ `paymentData` array-তে নতুন payment item থাকবে। সব item এক call-এ পাঠালে প্রথম payment-এর পর refresh-resume হবে না।

## 4. Backend types

Backend-এর `order.types.ts`-এ body type বদলাবে:

```ts
export type PaymentType = "FULL" | "SPLIT";

export interface PaymentDataInput {
  paymentType: PaymentType;
  paymentMethod: string;
  amount: number;
  givenAmount: number;
  changeAmount: number;
  status?: string;
  splitIndex?: number;
}

export interface OrderRequestBody {
  branchId?: string;
  customerDetails: CustomerDetails;
  orderStatus?: OrderStatus | string;
  paymentStatus?: string;
  orderNumber?: string;
  bills: Bills;
  items: OrderItemInput[];
  table: number;
  splitCount?: number;
  paymentData: PaymentDataInput[];

  // paymentType এবং splitPayments আর থাকবে না
}

export interface AddOrderPaymentBody {
  paymentData: [PaymentDataInput];
}
```

API-তে `paymentType` string পাঠালেও backend TypeScript-এ union type দিয়ে `"FULL"`/`"SPLIT"`-এর বাইরে invalid value ঠেকানো যায়। Database column তবুও String।

## 5. Backend validation: equal split amount

Equal amount backend-এও যাচাই করা উচিত—নইলে API সরাসরি call করে unequal cash amounts পাঠানো সম্ভব হবে। Cents-এ ভাগ করলে rounding নির্ভুল থাকে:

```ts
const expectedShareCents = (
  totalCents: number,
  count: number,
  splitIndex: number,
) => {
  const base = Math.floor(totalCents / count);
  const extraCents = totalCents % count;

  // splitIndex এখানে 1-based
  return base + (splitIndex <= extraCents ? 1 : 0);
};

const validateSplitPayment = (
  payment: PaymentDataInput,
  totalCents: number,
  splitCount: number,
  expectedIndex: number,
) => {
  if (payment.paymentType !== "SPLIT") {
    throw new Error("Payment type must be SPLIT");
  }

  if (payment.paymentMethod.toLowerCase() !== "cash") {
    throw new Error("Split payment currently supports cash only");
  }

  if (payment.splitIndex !== expectedIndex) {
    throw new Error("Unexpected split payment sequence");
  }

  const amountCents = Math.round(Number(payment.amount) * 100);
  const expectedCents = expectedShareCents(
    totalCents,
    splitCount,
    expectedIndex,
  );

  if (amountCents !== expectedCents) {
    throw new Error("Split amount does not match equal share");
  }
};
```

যেমন `100.01` দুই ভাগ হলে frontend/backend একই নিয়মে `50.01` এবং `50.00` আশা করবে।

## 6. Backend: payment row তৈরি

Request-এর `amount` database-এর `OrderPayment.totalAmount`-এ map হবে:

```ts
const toOrderPaymentCreateData = (payment: PaymentDataInput) => ({
  paymentType: payment.paymentType,
  splitIndex: payment.splitIndex ?? null,
  status: payment.status ?? "paid",
  totalAmount: payment.amount,
  dueAmount: 0,
  givenAmount: payment.givenAmount,
  changeAmount: payment.changeAmount,
  paymentMethod: payment.paymentMethod,
  currency: "USD",
  paidAt: new Date(),
});
```

### প্রথম payment-এর সময় order create

বর্তমান `createOrder`-এর authorization, item validation এবং total calculation রেখে, payment section-এ নিচের কাজ হবে:

```ts
const firstPayment = body.paymentData[0];

const order = await prisma.order.create({
  data: {
    ...existingOrderFields,
    splitCount: body.splitCount ?? null,
    paymentStatus:
      firstPayment.paymentType === "FULL" ? "paid" : "partial",
    payments: {
      create: body.paymentData.map(toOrderPaymentCreateData),
    },
  },
  include: {
    items: true,
    payments: true,
  },
});
```

বাস্তব code-এ `existingOrderFields`-এর জায়গায় তোমার service-এ ইতিমধ্যে তৈরি হওয়া `branchId`, `orderNumber`, `subtotal`, `discount`, `tax`, `tip`, `total`, `status`, `items` ইত্যাদি বসবে। Prisma nested `payments.create` দিয়ে order এবং প্রথম payment এক write operation-এ save হয়।

FULL-এর জন্য backend নিশ্চিত করবে: একটি payment entry আছে এবং তার amount order total-এর সমান। SPLIT-এর প্রথম create request-এ নিশ্চিত করবে `splitCount >= 2`, প্রথম payment-এর `splitIndex === 1`, এবং amount প্রথম equal share-এর সমান।

### পরের split payment save

একটি নতুন service/controller endpoint লাগবে। এর মূল transaction এমন:

```ts
const result = await prisma.$transaction(async (tx) => {
  const order = await tx.order.findUnique({
    where: { id: orderId },
    include: { payments: true },
  });

  if (!order) {
    throw new Error("Order not found");
  }

  if (!order.splitCount) {
    throw new Error("Order is not a split payment");
  }

  const payment = body.paymentData[0];
  const nextIndex = order.payments.length + 1;
  const totalCents = Math.round(Number(order.total) * 100);

  validateSplitPayment(
    payment,
    totalCents,
    order.splitCount,
    nextIndex,
  );

  await tx.orderPayment.create({
    data: {
      order: { connect: { id: orderId } },
      ...toOrderPaymentCreateData(payment),
    },
  });

  const payments = await tx.orderPayment.findMany({
    where: { orderId },
  });

  const paidCents = payments.reduce(
    (sum, row) => sum + Math.round(Number(row.totalAmount) * 100),
    0,
  );

  return tx.order.update({
    where: { id: orderId },
    data: {
      paymentStatus: paidCents >= totalCents ? "paid" : "partial",
    },
    include: { payments: true },
  });
});
```

এটা **flow-এর reference code**, তোমার service-এর `AppError`/HTTP error handling অনুযায়ী `throw new Error(...)` অংশগুলো বদলাতে হবে। `@@unique([orderId, splitIndex])` একই ভাগ duplicate হওয়া আটকাবে; duplicate constraint error-ও controller/service-এ handle করতে হবে।

## 7. API routes

বর্তমানে `order.route.ts`-এ order create route আছে। এর সঙ্গে payment যোগ করার route যোগ হবে:

```ts
router.route("/")
  .post(isVerifiedUser, resolveTenantConfig, order.addOrder);

router.route("/:id/payments")
  .post(isVerifiedUser, resolveTenantConfig, order.addOrderPayment);
```

Controller-ууд existing project style-এ service call করে response ফেরাবে:

```ts
export const addOrderPayment = async (req, res, next) => {
  try {
    const orderId = Number(req.params.id);
    const order = await addPaymentToOrder(orderId, req.body);

    res.status(201).json({
      success: true,
      data: { order },
    });
  } catch (error) {
    next(error);
  }
};
```

`GET /order/:id` দিয়ে refresh-এর পরে order এবং `payments` আনতে হবে। Confirm করো যে get-order response-এ `payments` include আছে।

## 8. Frontend: প্রতিবার payment save করে তারপর এগোনো

বর্তমান frontend প্রথম payment local state-এ রাখে। পরিবর্তে:

```ts
const payment: PaymentData = {
  paymentType: "SPLIT",
  splitIndex: activePerson + 1,
  paymentMethod: "cash",
  amount: activeShareCents / 100,
  givenAmount: details.givenCash ?? 0,
  changeAmount: details.change ?? 0,
  status: "paid",
};

let response;

if (!currentOrderId) {
  // প্রথম person: order + first payment তৈরি
  response = await createOrder({
    ...orderFields,
    splitCount,
    paymentData: [payment],
  });

  const order = response.data.data.order;
  setCurrentOrderId(order.id);
  localStorage.setItem("pendingSplitOrderId", String(order.id));
} else {
  // পরের person: existing order-এ payment যোগ
  response = await addOrderPayment(currentOrderId, payment);
}

// API save সফল হলেই পরের person-এ যাও
setCashSplitPayments(response.data.data.order.payments);
setActivePerson((person) => person + 1);
```

API call fail করলে `setActivePerson` করা যাবে না—ব্যক্তিকে একই ধাপে রেখে retry দেখাতে হবে। কারণ cash ইতিমধ্যে নেওয়া হয়ে থাকলে, duplicate cash collection ঠেকাতে payment save/retry flow সাবধানে করতে হবে।

Refresh-এর পরে:

```ts
const savedOrderId = localStorage.getItem("pendingSplitOrderId");

if (savedOrderId) {
  const response = await getOrderById(savedOrderId);
  const order = response.data.data;

  setCurrentOrderId(order.id);
  setCashSplitPayments(order.payments);

  const completedCount = order.payments.filter(
    (payment) => payment.status === "paid",
  ).length;

  setActivePerson(completedCount);
}
```

Database হবে progress-এর source of truth; `localStorage` শুধু order ID খুঁজে পেতে সাহায্য করবে। অন্য device থেকেও resume করতে হলে order number/table দিয়ে backend lookup দরকার।

## 9. Save হওয়ার পর response কেমন

প্রথম ব্যক্তির 50 save হলে:

```json
{
  "success": true,
  "data": {
    "order": {
      "id": 501,
      "total": "100",
      "splitCount": 2,
      "paymentStatus": "partial",
      "payments": [
        {
          "id": 9001,
          "orderId": 501,
          "paymentType": "SPLIT",
          "splitIndex": 1,
          "paymentMethod": "cash",
          "totalAmount": "50",
          "givenAmount": "50",
          "changeAmount": "0",
          "status": "paid"
        }
      ]
    }
  }
}
```

দ্বিতীয় ব্যক্তির 50 save হলে একই order-এ দ্বিতীয় row যোগ হবে, `paymentStatus` হবে `"paid"`, এবং `payments`-এ দুইটি entry থাকবে। `paymentData` array **request format**—database-এ array JSON হিসেবে জমা হবে না; প্রতিটি entry `order_payments`-এ আলাদা row হবে।

## 10. Migration এবং কাজের পরিমাণ

Migration-এ:

1. `orders.split_count` যোগ করতে হবে।
2. `order_payments.payment_type` ও `split_index` যোগ করতে হবে।
3. পুরোনো `orders.paymentType` থেকে বিদ্যমান payment rows-এ type copy করতে হবে।
4. তারপর `orders.paymentType` drop করতে হবে।
5. পুরোনো unpaid order-এ কোনো payment row না থাকলে সেগুলোর type transfer করার মতো row নেই—এটা migration policy-তে ঠিক করতে হবে।

Frontend modal, request types, API service, backend request types, create service, নতুন add-payment endpoint, get-order resume, schema migration—সবই বদলাবে। তাই কাজটা **মাঝারি complexity**: করা যায়, তবে শুধু field rename নয়। সবচেয়ে জরুরি safeguards হলো **প্রতি ভাগ save-এর পরই UI এগোনো, refresh-এ server থেকে progress তোলা, equal amount server-এ validate করা, আর duplicate retry আটকানো**।
