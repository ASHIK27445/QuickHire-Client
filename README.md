## ধাপ ১/২ — Database, types ও request/response contract

### 1. Database schema-তে পরিবর্তন

`বর্তমান schema (1).prisma`-এ `Order.paymentType` সরবে। `OrderPayment`-এ String `paymentType` যোগ হবে। Refresh-এর পর split কোথায় ছিল বুঝতে `splitCount` ও `splitIndex` লাগবে।

```diff
model Order {
  // অন্যান্য বর্তমান fields থাকবে: id, branchId, orderNumber, totals,
  // status, items, table, device, customerInfo ইত্যাদি।

- paymentType String @default("FULL")
+ splitCount  Int?   @map("split_count")

  payments OrderPayment[]
}

model OrderPayment {
  id      Int   @id @default(autoincrement())
  orderId Int
  order   Order @relation(fields: [orderId], references: [id])

+ paymentType String  @map("payment_type")
+ splitIndex  Int?    @map("split_index")

  status        String
  totalAmount   Decimal  @db.Decimal(10, 2)
  dueAmount     Decimal? @db.Decimal(10, 2)
  givenAmount   Decimal? @db.Decimal(10, 2)
  changeAmount  Decimal? @db.Decimal(10, 2)
  paymentMethod String
  // বর্তমান processor/reference/currency/date fields থাকবে।

+ @@unique([orderId, splitIndex])
}
```

`paymentType` database-এ **String হবে, enum নয়**। TypeScript-এ অনুমোদিত মান সীমিত রাখতে union type রাখা যাবে—সেটা database enum হবে না।

`splitIndex` হলো split-এর ক্রম: প্রথম ভাগ `1`, দ্বিতীয় `2`। Unique constraint একই order-এর একই ভাগ retry হয়ে duplicate row হওয়া ঠেকাবে। FULL-এর জন্য `splitIndex` null থাকবে।

### 2. Migration-এ কী করতে হবে

Migration এক ধাপে পুরোনো field drop না করে এই ক্রমে করো:

1. `orders.split_count` যোগ করো।
2. `order_payments.payment_type` ও `order_payments.split_index` প্রথমে nullable হিসেবে যোগ করো।
3. পুরোনো `orders.paymentType` থেকে সংশ্লিষ্ট `order_payments.payment_type` backfill করো।
4. পুরোনো SPLIT order-এর payment rows-কে `createdAt`, তারপর `id` অনুযায়ী সাজিয়ে `splitIndex` দাও; পুরোনো complete split-এর `splitCount` row count দিয়ে backfill করা যাবে।
5. payment rows-এ `payment_type` পূরণ হয়েছে নিশ্চিত করে সেটি required করো।
6. শেষে `orders.paymentType` সরাও।

যেসব পুরোনো order-এর কোনো payment row নেই, তাদের type `OrderPayment`-এ backfill করার row নেই—migration-এ সেগুলোর জন্য আলাদা সিদ্ধান্ত লাগবে।

### 3. Payment input type

Frontend এবং backend—দুই জায়গাতেই array item-এর shape একই রাখব:

```ts
export type PaymentType = "FULL" | "SPLIT";

export interface PaymentData {
  paymentType: PaymentType;
  paymentMethod: string;
  amount: number;
  givenAmount: number;
  changeAmount: number;
  status?: string;
  splitIndex?: number;
}
```

`amount` API-তে payment-এর amount; backend database-এ এটাকে `OrderPayment.totalAmount`-এ map করবে। `paymentData` হবে এই object-গুলোর array—একটা object নয়।

### 4. Frontend order request type

বর্তমান `frontend bill.types.ts`-এ `splitPayments` ও `paymentData?: any` আছে। নতুন contract-এর payment-সম্পর্কিত অংশ:

```ts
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
    subtotalAfterDiscount?: number;
    tax: number;
    totalWithTax: number;
    discount: number;
    tip: number;
  };

  items: OrderItem[];
  table?: number;
  date?: string;
  branchId?: string | null;

  paymentData: PaymentData[];

  // থাকবে না:
  // paymentType: "FULL" | "SPLIT"
  // splitPayments: SplitPaymentData[]
  // top-level paymentMethod
}
```

`paymentType` প্রতিটি `paymentData` item-এ থাকবে। `splitPayments` আলাদা field হিসেবে থাকবে না। Payment method-ও প্রতিটি payment item-এ আছে, তাই নতুন API contract-এ top-level `paymentMethod` duplicate করে পাঠানোর দরকার নেই।

### 5. Backend request types

Backend-এর `order.types.ts`-এও একই shape লাগবে:

```ts
export interface PaymentDataInput {
  paymentType: "FULL" | "SPLIT";
  paymentMethod: string;
  amount: number;
  givenAmount: number;
  changeAmount: number;
  status?: string;
  splitIndex?: number;
}

export interface OrderRequestBody {
  branchId?: string;
  deviceId?: string;
  customerDetails: CustomerDetails;
  orderStatus?: OrderStatus | string;
  paymentStatus?: string;
  orderNumber?: string;
  bills: Bills;
  items: OrderItemInput[];
  table: number;
  date?: string;

  splitCount?: number;
  paymentData: PaymentDataInput[];
}

export interface AddOrderPaymentBody {
  paymentData: [PaymentDataInput];
}
```

Initial request-এ order details-সহ payment entry যাবে। Existing order-এ payment যোগ করার request-এ `paymentData` array-তে একটিই নতুন entry যাবে।

### 6. Request JSON — FULL

FULL হলে প্রথম ও একমাত্র request-এই order ও একটি payment row তৈরি হবে:

```json
{
  "customerDetails": {
    "name": "Rahim",
    "phone": "01700000000",
    "guests": 1
  },
  "paymentStatus": "paid",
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
  "table": 7,
  "paymentData": [
    {
      "paymentType": "FULL",
      "paymentMethod": "cash",
      "amount": 100,
      "givenAmount": 120,
      "changeAmount": 20,
      "status": "paid"
    }
  ]
}
```

এতে `orders`-এ একটি row, `order_payments`-এ `paymentType = "FULL"`-সহ একটি row হবে।

### 7. Request JSON — Equal SPLIT, প্রথম payment

Total `100`, split count `2`: প্রথম ব্যক্তি `50` cash দিলে order-সহ **පළමු payment row** তখনই save হবে:

```json
{
  "customerDetails": {
    "name": "Rahim",
    "phone": "01700000000",
    "guests": 2
  },
  "splitCount": 2,
  "paymentStatus": "partial",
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
  "table": 7,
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
  ]
}
```

### 8. Request JSON — Equal SPLIT, পরের payment

দ্বিতীয় ব্যক্তির payment-এ order create হবে না; existing order-এ payment যোগ হবে:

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

### 9. Expected response shape

Response-এ `paymentType` order object-এ নয়; `payments[]`-এর প্রতিটি row-তে থাকবে:

```json
{
  "success": true,
  "data": {
    "order": {
      "id": 501,
      "total": 100,
      "splitCount": 2,
      "paymentStatus": "partial",
      "payments": [
        {
          "id": 9001,
          "orderId": 501,
          "paymentType": "SPLIT",
          "splitIndex": 1,
          "paymentMethod": "cash",
          "totalAmount": 50,
          "givenAmount": 50,
          "changeAmount": 0,
          "status": "paid"
        }
      ]
    }
  }
}
```

দ্বিতীয় payment save হলে `payments`-এ দ্বিতীয় item যোগ হবে এবং order-এর `paymentStatus` `"paid"` হবে।

**ধাপ ১-এ এখানেই থামছি।** `continue` বললে ধাপ ২-এ actual existing files ধরে backend create/add-payment service, controller/routes/export, frontend API/mutation, modal-এর প্রতি-share save, refresh resume, partial success-এর সময় cart-clear আটকানো—সব দেখাব।




Search for `getOrderById|/order/\$\{.*\}|/order/`

Read , lines 75 to 155
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-font\\features\\cashBillModal\\hooks\\useCashBillAllCalbackFnc.ts",
  "view_range": [
    75,
    155
  ]
}

Read , lines 190 to 290
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\types\\order.types.ts",
  "view_range": [
    190,
    290
  ]
}

Read , lines 380 to 500
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\utils\\order.utils.ts",
  "view_range": [
    380,
    500
  ]
}

## ধাপ ২/২ — Backend save, frontend modal, API call ও refresh-resume

আগের ধাপের contract অনুযায়ী `paymentType` থাকবে `OrderPayment`-এ, `paymentData` হবে array, এবং প্রতি ভাগ confirm হলেই save হবে। **এই ধাপের code-গুলো proposed implementation**—বর্তমান files-এর payment-specific অংশে বসবে; existing auth, branch permission, item lookup ও bill calculation রেখে দিতে হবে।

### A. Backend: initial order-এর সঙ্গে প্রথম payment save

`order.create.service.ts`-এ বর্তমান `paymentData`/`splitPayments` থেকে `paymentCreateData` বানানোর block-টি সরিয়ে নিচের validation ও mapping বসবে। এটি existing order authorization, `orderItemsData` তৈরি এবং `totalAmount` হিসাবের পরে, `prisma.order.create`-এর আগে চলবে।

```ts
const cents = (amount: number) => Math.round(amount * 100);

const expectedShareCents = (
  totalCents: number,
  count: number,
  splitIndex: number,
) => {
  const baseCents = Math.floor(totalCents / count);
  const remainingCents = totalCents % count;

  return baseCents + (splitIndex <= remainingCents ? 1 : 0);
};

const validateCash = (payment: PaymentDataInput) => {
  const amountCents = cents(Number(payment.amount));
  const givenCents = cents(Number(payment.givenAmount));
  const changeCents = cents(Number(payment.changeAmount));

  if (payment.paymentMethod.toLowerCase() !== "cash") {
    throw createHttpError(400, "Split payment currently supports cash only");
  }

  if (
    !Number.isFinite(Number(payment.amount)) ||
    !Number.isFinite(Number(payment.givenAmount)) ||
    !Number.isFinite(Number(payment.changeAmount)) ||
    amountCents <= 0 ||
    givenCents < amountCents ||
    changeCents !== givenCents - amountCents
  ) {
    throw createHttpError(400, "Invalid cash payment values");
  }
};

const paymentEntries = reqBody.paymentData;

if (!Array.isArray(paymentEntries) || paymentEntries.length !== 1) {
  throw createHttpError(
    400,
    "Create-order request must include exactly one payment",
  );
}

const firstPayment = paymentEntries[0];
const orderTotalCents = cents(Number(totalAmount));

if (firstPayment.paymentType === "FULL") {
  if (cents(Number(firstPayment.amount)) !== orderTotalCents) {
    throw createHttpError(400, "Full payment must equal the order total");
  }
} else if (firstPayment.paymentType === "SPLIT") {
  if (!reqBody.splitCount || reqBody.splitCount < 2) {
    throw createHttpError(400, "Split count must be at least two");
  }

  if (reqBody.splitCount > orderTotalCents) {
    throw createHttpError(400, "Split count is too large for this total");
  }

  if (firstPayment.splitIndex !== 1) {
    throw createHttpError(400, "The first split payment must have index 1");
  }

  validateCash(firstPayment);

  const expectedCents = expectedShareCents(
    orderTotalCents,
    reqBody.splitCount,
    1,
  );

  if (cents(Number(firstPayment.amount)) !== expectedCents) {
    throw createHttpError(400, "First payment does not match equal split");
  }
} else {
  throw createHttpError(400, "Invalid payment type");
}

const firstPaymentRow = {
  paymentType: firstPayment.paymentType,
  splitIndex: firstPayment.splitIndex ?? null,
  status: firstPayment.status ?? "paid",
  totalAmount: Number(firstPayment.amount),
  dueAmount: 0,
  givenAmount: Number(firstPayment.givenAmount),
  changeAmount: Number(firstPayment.changeAmount),
  paymentMethod: firstPayment.paymentMethod,
  currency: "USD",
  paidAt: new Date(),
};
```

তারপর existing order create-এ `paymentType` আর লিখবে না; `splitCount`, payment status এবং প্রথম payment যোগ করবে:

```ts
const order = await orderRepository.createOrder({
  data: {
    branchId,
    deviceId: deviceId || null,
    orderNumber,
    tableId: table || null,
    subtotal: subtotalAmount,
    discount: discountAmount,
    tax: taxAmountFinal,
    tip: tipAmountFinal,
    total: totalAmount,
    status: parsedOrderStatus,
    splitCount:
      firstPayment.paymentType === "SPLIT"
        ? reqBody.splitCount
        : null,
    paymentStatus:
      firstPayment.paymentType === "FULL" ? "paid" : "partial",
    notes: null,
    items: {
      create: orderItemsData,
    },
    payments: {
      create: [firstPaymentRow],
    },
  },
  include: {
    ...orderUtils.buildOrderInclude(true),
    payments: true,
  },
});
```

এটা **একটি nested Prisma write**: order তৈরি হলে প্রথম payment row-টিও order-এর সঙ্গে save হয়। FULL payment হলে array-র item `FULL`, split-এ প্রথম item `SPLIT`.

> Initial request retry হলে একই `orderNumber` আবার create করার চেষ্টা হবে। Frontend-এ split order number প্রথম payment-এর আগেই persist করতে হবে; backend-এ একই `orderNumber`-এর order থাকলে তার saved first payment মিলিয়ে existing order ফেরত দেওয়ার idempotent check যোগ করতে হবে। শুধু unique constraint error ফেরানো যথেষ্ট নয়।

### B. Backend: পরের ব্যক্তির payment যোগ করার service

নতুন file রাখা যেতে পারে: `src-back/modules/order/services/order.payment.service.ts`.

```ts
import createHttpError from "http-errors";
import { prisma } from "../../../lib/prisma";
import { AuthenticatedUser } from "../../auth/types/auth.types";
import * as orderUtils from "../utils/order.utils";
import { AddOrderPaymentBody } from "../types/order.types";

const cents = (amount: number) => Math.round(amount * 100);

const expectedShareCents = (
  totalCents: number,
  count: number,
  splitIndex: number,
) => {
  const baseCents = Math.floor(totalCents / count);
  const remainingCents = totalCents % count;

  return baseCents + (splitIndex <= remainingCents ? 1 : 0);
};

export const addOrderPayment = async (
  orderId: number,
  body: AddOrderPaymentBody,
  user: AuthenticatedUser,
  clientId: string,
) => {
  if (!Number.isInteger(orderId) || orderId <= 0) {
    throw createHttpError(400, "Invalid order ID");
  }

  if (!Array.isArray(body.paymentData) || body.paymentData.length !== 1) {
    throw createHttpError(400, "Send exactly one payment per request");
  }

  const dbUser = await orderUtils.getAuthenticatedUser(user);
  const role = orderUtils.getUserRole(dbUser);
  const isRootAdmin = orderUtils.isRootAdminUser(dbUser);

  if (
    !isRootAdmin &&
    role !== "admin" &&
    role !== "manager" &&
    role !== "cashier" &&
    role !== "waiter"
  ) {
    throw createHttpError(403, "Access denied");
  }

  const branchId = orderUtils.getBranchIdForUser(dbUser, body.branchId);
  await orderUtils.verifyBranchAccess(branchId, clientId);

  return prisma.$transaction(async (tx) => {
    const order = await tx.order.findFirst({
      where: { id: orderId, branchId },
      include: { payments: true },
    });

    if (!order) {
      throw createHttpError(404, "Order not found");
    }

    if (!order.splitCount) {
      throw createHttpError(400, "Order is not a split payment");
    }

    if (order.paymentStatus.toLowerCase() === "paid") {
      throw createHttpError(409, "Order is already paid");
    }

    const payment = body.paymentData[0];

    if (payment.paymentType !== "SPLIT") {
      throw createHttpError(400, "Payment type must be SPLIT");
    }

    const totalCents = cents(Number(order.total));
    const requestedIndex = payment.splitIndex;

    if (!requestedIndex) {
      throw createHttpError(400, "splitIndex is required");
    }

    // Idempotent retry: same successful split may return current order.
    const alreadySaved = order.payments.find(
      (row) => row.splitIndex === requestedIndex,
    );

    if (alreadySaved) {
      const samePayment =
        alreadySaved.paymentType === payment.paymentType &&
        alreadySaved.paymentMethod === payment.paymentMethod &&
        cents(Number(alreadySaved.totalAmount)) === cents(payment.amount) &&
        cents(Number(alreadySaved.givenAmount ?? 0)) ===
          cents(payment.givenAmount) &&
        cents(Number(alreadySaved.changeAmount ?? 0)) ===
          cents(payment.changeAmount);

      if (!samePayment) {
        throw createHttpError(
          409,
          "This split index was already saved with different values",
        );
      }

      return order;
    }

    const nextIndex = order.payments.length + 1;

    if (requestedIndex !== nextIndex) {
      throw createHttpError(409, "Unexpected split payment sequence");
    }

    if (nextIndex > order.splitCount) {
      throw createHttpError(409, "All split payments are already recorded");
    }

    const amountCents = cents(Number(payment.amount));
    const expectedCents = expectedShareCents(
      totalCents,
      order.splitCount,
      nextIndex,
    );

    const givenCents = cents(Number(payment.givenAmount));
    const changeCents = cents(Number(payment.changeAmount));

    if (
      payment.paymentMethod.toLowerCase() !== "cash" ||
      amountCents !== expectedCents ||
      givenCents < amountCents ||
      changeCents !== givenCents - amountCents
    ) {
      throw createHttpError(400, "Invalid equal cash split payment");
    }

    await tx.orderPayment.create({
      data: {
        orderId: order.id,
        paymentType: "SPLIT",
        splitIndex: nextIndex,
        status: payment.status ?? "paid",
        totalAmount: Number(payment.amount),
        dueAmount: 0,
        givenAmount: Number(payment.givenAmount),
        changeAmount: Number(payment.changeAmount),
        paymentMethod: payment.paymentMethod,
        currency: "USD",
        paidAt: new Date(),
      },
    });

    const savedPayments = await tx.orderPayment.findMany({
      where: { orderId: order.id },
    });

    const paidCents = savedPayments.reduce(
      (sum, row) => sum + cents(Number(row.totalAmount)),
      0,
    );

    return tx.order.update({
      where: { id: order.id },
      data: {
        paymentStatus: paidCents >= totalCents ? "paid" : "partial",
      },
      include: {
        table: true,
        items: {
          include: {
            addons: { include: { addon: true } },
            dish: true,
          },
        },
        payments: true,
      },
    });
  });
};
```

এই service-এ branch access check রাখা হয়েছে। তোমার authenticated user-এর permission logic বা tenant lookup আলাদা হলে সেটি existing order access helper-এর নিয়ম মেনে রাখতে হবে।

### C. Backend controller, export ও route

নতুন controller, যেমন `src-back/modules/order/controllers/order.payment.controller.ts`:

```ts
import { Request, Response, NextFunction } from "express";
import { AuthenticatedUser } from "../../auth/types/auth.types";
import { addOrderPayment } from "../services/order.payment.service";
import { AddOrderPaymentBody } from "../types/order.types";

export const addOrderPaymentController = async (
  req: Request<{ id: string }, {}, AddOrderPaymentBody>,
  res: Response,
  next: NextFunction,
): Promise<void> => {
  try {
    const orderId = Number(req.params.id);
    const user = req.user as AuthenticatedUser;
    const clientId = req.query.client_id as string;

    const order = await addOrderPayment(orderId, req.body, user, clientId);

    res.status(201).json({
      success: true,
      message: "Payment saved successfully",
      data: { order },
    });
  } catch (error) {
    next(error);
  }
};
```

`order/index.ts`-এ export যোগ করো:

```ts
import { addOrderPaymentController } from "./controllers/order.payment.controller";

export const order = {
  addOrder,
  addOrderPaymentController,
  getOrderByIdController,
  getOrdersController,
  getOrdersByTableController,
  updateOrderStatusController,
  updateOrderItemStatusController,
  updateOrderController,
};
```

`order.route.ts`-এ endpoint যোগ হবে:

```ts
router
  .route("/:id/payments")
  .post(
    isVerifiedUser,
    resolveTenantConfig,
    order.addOrderPaymentController,
  );
```

### D. GET response type ও formatter

`order.types.ts`-এ:

```ts
export interface PaymentResponse {
  id: number;
  orderId: number;
  paymentType: string;
  splitIndex: number | null;
  status: string;
  totalAmount: number;
  dueAmount: number | null;
  givenAmount: number | null;
  changeAmount: number | null;
  paymentMethod: string;
  currency: string | null;
  paidAt: Date | null;
  createdAt: Date;
  updatedAt: Date;
}

export interface OrderResponse {
  id: number;
  branchId: string;
  orderNumber: string;
  total: number;
  paymentStatus: string;
  splitCount: number | null;
  payments: PaymentResponse[];
  // table, items, device, অন্যান্য fields আগের মতো
}
```

`order.utils.ts`-এর payment mapper-এ নতুন fields যোগ হবে, আর order-level `paymentType` output সরবে:

```ts
payments = order.payments.map((payment) => ({
  id: payment.id,
  orderId: payment.orderId,
  paymentType: payment.paymentType,
  splitIndex: payment.splitIndex,
  status: payment.status,
  totalAmount: Number(payment.totalAmount),
  dueAmount:
    payment.dueAmount == null ? null : Number(payment.dueAmount),
  givenAmount:
    payment.givenAmount == null ? null : Number(payment.givenAmount),
  changeAmount:
    payment.changeAmount == null ? null : Number(payment.changeAmount),
  paymentMethod: payment.paymentMethod,
  currency: payment.currency,
  paidAt: payment.paidAt,
  createdAt: payment.createdAt,
  updatedAt: payment.updatedAt,
}));

// OrderResponse তৈরির সময়:
const response = {
  id: order.id,
  branchId: order.branchId,
  orderNumber: order.orderNumber,
  total: Number(order.total),
  paymentStatus: order.paymentStatus,
  splitCount: order.splitCount,
  payments,
  // বর্তমান items, table, status, timestamps ইত্যাদি
};
```

`findOrderById`-এ payments include এখনই আছে—`order.repository.ts`—তাই GET endpoint দিয়ে refresh-এর পর data ফেরত পাওয়া সম্ভব; formatter-এ নতুন fields প্রকাশ করতে হবে।

---

## E. Frontend API service ও mutation

`services/index.ts`-এ payment append service যোগ হবে। `client_id` query এবং selected branch ব্যবহারের existing pattern বজায় রাখো:

```ts
export const addOrderPayment = async (
  orderId: number,
  payment: PaymentData,
) => {
  const clientId = await getClientId();
  const branchId = await cookieService.getSelectedBranchId();

  return axiosWrapper.post(
    `/order/${orderId}/payments`,
    {
      branchId,
      paymentData: [payment],
    },
    {
      params: {
        client_id: clientId,
        branchId,
      },
    },
  );
};

export const fetchOrderById = async (orderId: number) => {
  const clientId = await getClientId();
  const branchId = await cookieService.getSelectedBranchId();

  return axiosWrapper.get(`/order/${orderId}`, {
    params: {
      client_id: clientId,
      branchId,
    },
  });
};
```

`useBillMutations.ts`-এ append mutation যোগ করো:

```ts
const addSplitPaymentMutation = useMutation({
  mutationFn: ({
    orderId,
    payment,
  }: {
    orderId: number;
    payment: PaymentData;
  }) => addOrderPayment(orderId, payment),

  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ["orders"] });
  },
});
```

`useBillMutations`-ийн return object-оос `addSplitPaymentMutation`-ийг `Bill.tsx` болон `useBillHandles` যেখান থেকে ব্যবহার করবে সেখানে নিতে হবে।

## F. Frontend payment handler: প্রথম call create, পরেরগুলো append

`useBillHandles.ts`-এর options-এ setter ও append mutation pass করতে হবে:

```ts
interface UseBillHandlesOptions {
  // current options...
  currentOrderId?: string | number | null;
  setCurrentOrderId: (id: number) => void;
  setCurrentOrderNumber: (number: string) => void;
  addSplitPaymentMutation: {
    mutateAsync: (args: {
      orderId: number;
      payment: PaymentData;
    }) => Promise<any>;
  };
  handlePaidOrderSuccess: (response: any) => Promise<void>;
}
```

`Bill.tsx`-এ `useBillStates()` থেকে `setCurrentOrderId`/`setCurrentOrderNumber` ইতিমধ্যে আছে; সেগুলো `useBillHandles`-এ pass করো। `handlePaidOrderSuccess`-ও pass করো।

`handlePaymentConfirm`-এর signature-এ পুরো split list নয়, বর্তমান payment entry আসবে:

```ts
const handlePaymentConfirm = useCallback(
  async (
    paymentDetails: PaymentDetails,
    tag: PrinterTag,
    paymentData: PaymentData[],
    splitCount?: number,
  ) => {
    const payment = paymentData[0];

    if (!payment) {
      throw new Error("Missing payment data");
    }

    const bills = {
      total,
      subtotalAfterDiscount,
      tax: paymentDetails.taxAmount ?? 0,
      totalWithTax: roundToTwoDecimals(
        subtotalAfterDiscount + (paymentDetails.taxAmount ?? 0),
      ),
      discount: paymentDetails.discountAmount ?? 0,
      tip: roundToTwoDecimals(paymentDetails.tipAmount ?? 0),
    };

    const orderBody: OrderData = {
      customerDetails: {
        name: customerName || "Guest",
        phone: customerPhone || "",
        guests: customerGuests || 1,
      },
      orderStatus: "In Progress",
      paymentStatus:
        payment.paymentType === "FULL" ? "paid" : "partial",
      orderNumber:
        paymentDetails.orderNumber ??
        (currentOrderNumber ? String(currentOrderNumber) : undefined),
      splitCount:
        payment.paymentType === "SPLIT" ? splitCount : undefined,
      bills,
      items: transformCartItems,
      table: customerTable?.id ?? customerTable?.tableId,
      date: getLocalOrderDate(),
      branchId,
      paymentData: [payment],
    };

    let response: any;

    if (payment.paymentType === "FULL" || !currentOrderId) {
      // FULL order, অথবা split-এর প্রথম payment: create order
      response = await createPaidOrderMutation.mutateAsync(orderBody);
    } else {
      // Split-এর পরের ব্যক্তি: একই order-এ payment যোগ
      response = await addSplitPaymentMutation.mutateAsync({
        orderId: Number(currentOrderId),
        payment,
      });
    }

    const order = response.data?.data?.order ?? response.data?.data;

    if (!order?.id) {
      throw new Error("Payment response did not contain an order");
    }

    setCurrentOrderId(order.id);
    setCurrentOrderNumber(String(order.orderNumber));

    if (order.paymentStatus?.toLowerCase() === "paid") {
      localStorage.removeItem("pendingSplitOrderId");

      // Full order হলে existing success effect এটি handle করে;
      // append-payment response হলে finalizer সরাসরি চালাতে হবে।
      if (payment.paymentType === "SPLIT" && currentOrderId) {
        await handlePaidOrderSuccess({ data: { data: { order } } });
      }
    } else {
      localStorage.setItem("pendingSplitOrderId", String(order.id));
    }

    return order;
  },
  [
    total,
    subtotalAfterDiscount,
    roundToTwoDecimals,
    transformCartItems,
    customerName,
    customerPhone,
    customerGuests,
    customerTable,
    branchId,
    currentOrderId,
    currentOrderNumber,
    createPaidOrderMutation,
    addSplitPaymentMutation,
    setCurrentOrderId,
    setCurrentOrderNumber,
    handlePaidOrderSuccess,
  ],
);
```

`OrderData`-তে `paymentType`, `splitPayments`, top-level `paymentMethod` field-গুলো remove කරো। `paymentData`-র payment object-ই source of truth।

## G. Modal: প্রতিটি ব্যক্তির confirm-এর পর server save

`CashBillModal.tsx`-এর বর্তমান code প্রথম ব্যক্তির payment শুধু local state-এ জমা করে; সেটি বদলাবে। প্রতিবার confirm-এ এক payment item বানিয়ে callback call করবে:

```ts
const currentPayment: PaymentData = {
  paymentType: "SPLIT",
  splitIndex: activePerson + 1,
  paymentMethod: "cash",
  amount: activeShareCents / 100,
  givenAmount: details.givenCash ?? 0,
  changeAmount: details.change ?? 0,
  status: "paid",
};

const sharedOrderNumber = getSplitOrderNumber();

// API save success না হওয়া পর্যন্ত পরের person-এ যেও না
const savedOrder = await onConfirm(
  { ...details, orderNumber: sharedOrderNumber },
  tag as PrinterTag,
  [currentPayment],
  splitCount,
);

setCashSplitPayments(
  (savedOrder.payments ?? []).map((p: PaymentResponse) => ({
    paymentType: "SPLIT",
    splitIndex: p.splitIndex,
    paymentMethod: p.paymentMethod,
    amount: p.totalAmount,
    givenAmount: p.givenAmount ?? 0,
    changeAmount: p.changeAmount ?? 0,
    status: p.status,
  })),
);

setSplitShareReceipt(shareReceipt);
setReceipt({
  details,
  items: transformCartItems,
  subtotal,
});

setShowCashPaymentConfirmation?.(true);
```

শেষ ব্যক্তির পর `handleCashPaymentDone` existing logic অনুযায়ী modal শেষ করবে। **প্রথম বা মাঝের ব্যক্তির পর `onCashPaymentDone`/cart cleanup চালানো যাবে না।**

FULL payment-এও callback একই shape ব্যবহার করবে, শুধু array-তে এক item:

```ts
const fullPayment: PaymentData = {
  paymentType: "FULL",
  paymentMethod: details.method || "cash",
  amount: calculator.finalAmountCents / 100,
  givenAmount: details.givenCash ?? calculator.finalAmountCents / 100,
  changeAmount: details.change ?? 0,
  status: "paid",
};

await onConfirm(details, tag as PrinterTag, [fullPayment]);
```

## H. সবচেয়ে গুরুত্বপূর্ণ side effect: partial হলে cart clear করা যাবে না

বর্তমানে `useBillEffects.ts` `createPaidOrderMutation`-এর success-এ সব response-কে `handlePaidOrderSuccess`-এ পাঠায়। আর `useBillOrderSuccess.ts`-এর ওই handler cart clear করে ও “Payment completed” দেখায়।

`handlePaidOrderSuccess`-এ order বের করার পর এই guard বসাতে হবে:

```ts
if (orderData.paymentStatus?.toLowerCase() !== "paid") {
  setCurrentOrderId(orderData.id);
  setCurrentOrderNumber(orderData.orderNumber);
  return;
}
```

এতে first split request-এর `"partial"` response cart clear করবে না। `useBillHandles.ts`-এ থাকা `clearOnComplete(dispatch)`-ও **শুধু `paymentStatus === "paid"` হলে** চালাতে হবে।

Full-order success effect যেন একই result দুইবার process না করে—existing `processedPaidOrderIdRef` আছে; সেটি রেখে দাও। Final split payment `addSplitPaymentMutation` থেকে আসে বলে final response-এ paid হলে `handlePaidOrderSuccess` সরাসরি call করতে হবে, যেমন উপরের handler-এ।

## I. Refresh থেকে resume

`Bill.tsx` mount হলে `pendingSplitOrderId` থাকলে backend থেকে order আনবে। API থেকে `splitCount` ও saved `payments` ফেরত আসবে:

```ts
useEffect(() => {
  const savedOrderId = localStorage.getItem("pendingSplitOrderId");
  if (!savedOrderId) return;

  const orderId = Number(savedOrderId);

  fetchOrderById(orderId)
    .then((response) => {
      const order = response.data?.data?.data ?? response.data?.data;

      if (!order?.id) {
        throw new Error("Saved split order was not found");
      }

      if (order.paymentStatus?.toLowerCase() === "paid") {
        localStorage.removeItem("pendingSplitOrderId");
        return;
      }

      setCurrentOrderId(order.id);
      setCurrentOrderNumber(order.orderNumber);
      setSplitResume({
        orderId: order.id,
        splitCount: order.splitCount,
        payments: order.payments ?? [],
      });
      setIsPaymentModalOpen(true);
    })
    .catch((error) => {
      console.error("Could not resume split payment:", error);
      // error UI/toast দেখাও; silently saved ID delete করো না
    });
}, [
  setCurrentOrderId,
  setCurrentOrderNumber,
  setIsPaymentModalOpen,
]);
```

`splitResume` state `useBillStates.ts`-এ যোগ করো এবং `Bill.tsx` থেকে modal-এ পাঠাও। Modal-এ resume data এলে `paymentType="SPLIT"`, `splitCount`, saved `payments` সেট করে `activePerson = payments.length` করতে হবে। শুধু `localStorage`-কে progress-এর source বানাবে না; **server-এর `order.payments` হবে source of truth**।

### এই ধাপে বদলানো/যোগ হওয়া files

- Backend: `schema (1).prisma`, `order.types.ts`, `order.create.service.ts`, নতুন `order.payment.service.ts`, নতুন payment controller, `order/index.ts`, `order.route.ts`, `order.utils.ts`.
- Frontend: `menu/types/bill.types.ts`, `cashBil.interface.ts`, `services/index.ts`, `useBillMutations.ts`, `CashBillModal.tsx`, `useBillHandles.ts`, `Bill.tsx`, `useBillStates.ts`, `useBillEffects.ts`, `useBillOrderSuccess.ts`.

এটাই দ্বিতীয় ধাপের সম্পূর্ণ payment-flow outline। বাস্তবে apply করার আগে migration command/schema path, error/toast helper, modal resume state-এর exact local types, আর payment response-এর existing API envelope project-এ মিলিয়ে নিতে হবে।
