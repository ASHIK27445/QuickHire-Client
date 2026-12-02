তুমি ঠিক বলেছ—আগেরটা design outline ছিল, existing modal-এ ঠিক কোন block বদলাবে সেটা সম্পূর্ণ দেখাইনি। এবার actual file structure ধরে ৩ ভাগে সাজাব: (১) schema/types, (২) backend API/save/resume, (৩) frontend modal/API/refresh; এখন প্রয়োজনীয় callback wiring-গুলো মিলিয়ে নিচ্ছি।

Search for `CashBillModal|handlePaymentConfirm|onConfirm=|createPaidOrderMutation`

Read , lines 1 to 180
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-font\\features\\bill\\hooks\\useBillHandles.ts",
  "view_range": [
    1,
    180
  ]
}

Read , lines 640 to 770
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-font\\features\\cashBillModal\\pages\\CashBillModal.tsx",
  "view_range": [
    640,
    770
  ]
}

Search for `export const getOrderById|buildOrderInclude\(|findOrderById`

Read 
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\index.ts"
}

Read 
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\order.route.ts"
}

Search for `formatOrderResponse|payments:.*map|paymentType:`

Read , lines 104 to 160
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\repository\\order.repository.ts",
  "view_range": [
    104,
    160
  ]
}

Read , lines 1 to 60
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\services\\order.get.service.ts",
  "view_range": [
    1,
    60
  ]
}

Read , lines 454 to 570
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-font\\features\\bill\\hooks\\useBillHandles.ts",
  "view_range": [
    454,
    570
  ]
}

Read , lines 390 to 500
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\utils\\order.utils.ts",
  "view_range": [
    390,
    500
  ]
}

Search for `handleCashConfirm|onConfirm\(`

Search for `handlePaidOrderSuccess|response\.data\.data\.order|paymentType`

Search for `payments = order\.payments|response: OrderResponse|paymentType: order\.paymen...`

Read , lines 112 to 150
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\controllers\\order.get.controller.ts",
  "view_range": [
    112,
    150
  ]
}

Read , lines 48 to 150
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-font\\features\\bill\\hooks\\useBillOrderSuccess.ts",
  "view_range": [
    48,
    150
  ]
}

Read , lines 400 to 455
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-font\\features\\bill\\pages\\Bill.tsx",
  "view_range": [
    400,
    455
  ]
}

Read , lines 210 to 300
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\types\\order.types.ts",
  "view_range": [
    210,
    300
  ]
}

Read 
Completed with input: {
  "path": "C:\\Users\\Lenovo\\Downloads\\src-font\\src-back\\modules\\order\\controllers\\order.create.controller.ts"
}

তুমি ঠিক বলেছ—আগের উত্তরগুলোতে modal-এর save/refresh side effects পুরো দেখাইনি। এবার **৩ ধাপে**, তোমার বর্তমান file structure ধরে payment flow-এর সব relevant অংশ দেখাচ্ছি। এটা proposed implementation; এখনো কোনো file modify করিনি। Existing auth, branch permission, item lookup, tax calculation-এর মতো order logic থাকবে—নিচে payment flow-এর যে অংশগুলো বদলাতে হবে সেগুলো সম্পূর্ণভাবে দেখানো হলো।

---

# ধাপ ১: Database, types এবং request format

## 1.1 Prisma schema

`বর্তমান schema (1).prisma`-তে `Order.paymentType` সরবে। `OrderPayment`-এ string হিসেবে `paymentType` থাকবে। Refresh-এর পরে split-এর অবস্থা ফেরত পেতে `splitCount` আর payment-গুলোর ক্রম জানতে `splitIndex` রাখছি।

```prisma
model Order {
  id            Int      @id @default(autoincrement())
  branchId      String   @map("branch_id")
  deviceId      String?  @map("device_id")
  orderNumber   String   @unique
  tableId       Int?
  table         Table?   @relation(fields: [tableId], references: [id])
  items         OrderItem[]

  subtotal      Decimal  @db.Decimal(10, 2)
  discount      Decimal  @default(0) @db.Decimal(10, 2)
  tax           Decimal  @default(0) @db.Decimal(10, 2)
  tip           Decimal  @default(0) @db.Decimal(10, 2)
  total         Decimal  @db.Decimal(10, 2)

  status        OrderStatus @default(PREPARING)
  paymentStatus String      @default("DUE")
  splitCount    Int?        @map("split_count")

  payments OrderPayment[]
  branch   Branch         @relation(fields: [branchId], references: [branchId])
  device   Device?        @relation(fields: [deviceId], references: [deviceId])

  @@map("orders")
}

model OrderPayment {
  id                       Int       @id @default(autoincrement())
  orderId                  Int
  order                    Order     @relation(fields: [orderId], references: [id])

  paymentType              String    @map("payment_type")
  splitIndex               Int?      @map("split_index")
  status                   String
  totalAmount              Decimal   @db.Decimal(10, 2)
  dueAmount                Decimal?  @db.Decimal(10, 2)
  givenAmount              Decimal?  @db.Decimal(10, 2)
  changeAmount             Decimal?  @db.Decimal(10, 2)
  paymentMethod            String
  processor                String?
  transactionId            String?
  referenceNumber          String?
  processorReferenceNumber String?
  cardBrand                String?
  lastFourDigits           String?
  authorizationCode        String?
  currency                 String?
  paidAt                   DateTime?
  createdAt                DateTime  @default(now())
  updatedAt                DateTime  @updatedAt

  orderCustomerInfoId Int?
  orderCustomerInfo   OrderCustomerInfo? @relation(fields: [orderCustomerInfoId], references: [id])

  @@unique([orderId, splitIndex])
  @@index([orderId])
  @@index([status])
  @@map("order_payments")
}
```

এখানে `paymentType` **String**, enum নয়। `splitIndex` একই ব্যক্তির payment retry হলে duplicate row আটকাতে সাহায্য করবে। `splitCount` order-এ রাখা হয়েছে কারণ `paymentType` order-এ রাখতে চাও না, কিন্তু refresh-এর পর split-এর মোট লোকসংখ্যা জানতে হবে।

## 1.2 Frontend types

`bill.types.ts`-এ বর্তমানে `splitPayments` আছে আর `paymentData` `any`। সেগুলোকে একটি typed `paymentData` array দিয়ে প্রতিস্থাপন করো:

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

  // FULL-এ একটি entry; staged SPLIT-এ প্রতি API call-এ নতুন entry
  paymentData: PaymentData[];
}
```

`CashBillModal-এর props type`-এ callback-টিও বদলাবে। এখন callback `splitPayments` নেয়; নতুন callback একটি payment save করবে এবং saved order ফেরত দেবে:

```ts
export interface CashBillModalProps {
  // ...বর্তমান অন্যান্য props

  onConfirm: (
    paymentDetails: PaymentDetails,
    tag: PrinterTag,
    paymentData: PaymentData[],
    splitCount?: number
  ) => Promise<OrderResponse>;
}
```

## 1.3 Request format

**FULL:** একটি `paymentData` entry, প্রথম POST-এই order ও payment তৈরি।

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

**Equal SPLIT:** প্রথম ব্যক্তির cash confirm হলেই প্রথম POST; সেখানে `paymentData`-তে **প্রথম ভাগটি** থাকবে। দ্বিতীয় ভাগ পরে আলাদা API call-এ যাবে।

```json
{
  "customerDetails": {
    "name": "Rahim",
    "phone": "01700000000",
    "guests": 2
  },
  "splitCount": 2,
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

দ্বিতীয় ব্যক্তির request:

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

`splitPayments` নেই। Database-এ request array JSON হিসেবে save হবে না; array-র প্রতিটি item `order_payments`-এ row হবে।

---

# ধাপ ২: Backend API, validation, database save এবং response

## 2.1 Backend types

`order.types.ts`-এ type-গুলো এভাবে වෙනස් হবে:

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
  deviceId?: string;
  customerDetails: CustomerDetails;
  orderStatus?: OrderStatus | string;
  paymentStatus?: string;
  orderNumber?: string;

  bills: Bills;
  items: OrderItemInput[];
  table: number;

  splitCount?: number;
  paymentData: PaymentDataInput[];

  // paymentType, splitPayments আর থাকবে না
}

export interface AddOrderPaymentBody {
  paymentData: [PaymentDataInput];
}

export interface PaymentResponse {
  id: number;
  orderId: number;
  paymentType: string;
  splitIndex?: number | null;
  status: string;
  totalAmount: number;
  dueAmount?: number | null;
  givenAmount?: number | null;
  changeAmount?: number | null;
  paymentMethod: string;
  currency?: string | null;
  paidAt?: Date | null;
  createdAt: Date;
  updatedAt: Date;
}

export interface OrderResponse {
  id: number;
  branchId: string;
  orderNumber: string;
  subtotal: number;
  discount: number;
  tax: number;
  tip: number;
  total: number;
  status: OrderStatus;
  paymentStatus: string;
  splitCount?: number | null;
  payments: PaymentResponse[];
  // table, items, device, timestamps ইত্যাদি আগের মতো
}
```

## 2.2 Equal split server-এও validate করা

Frontend ভাগ হিসাব করবে, কিন্তু backend-ও expected amount যাচাই করবে। না হলে API সরাসরি call করে `60 + 40` পাঠানো গেলেও শুধু sum মিলে বলে accept হয়ে যেতে পারে।

```ts
const cents = (amount: number) => Math.round(amount * 100);

const expectedShareCents = (
  totalCents: number,
  count: number,
  splitIndex: number,
) => {
  const baseCents = Math.floor(totalCents / count);
  const remainingCents = totalCents % count;

  // splitIndex 1-based; extra cents প্রথম ভাগগুলো পায়
  return baseCents + (splitIndex <= remainingCents ? 1 : 0);
};

const validateCashSplitPayment = (
  payment: PaymentDataInput,
  totalCents: number,
  splitCount: number,
  expectedIndex: number,
) => {
  if (payment.paymentType !== "SPLIT") {
    throw createHttpError(400, "Payment type must be SPLIT");
  }

  if (payment.paymentMethod.toLowerCase() !== "cash") {
    throw createHttpError(400, "Split payment currently supports cash only");
  }

  if (payment.splitIndex !== expectedIndex) {
    throw createHttpError(409, "Unexpected split payment sequence");
  }

  const expectedCents = expectedShareCents(
    totalCents,
    splitCount,
    expectedIndex,
  );

  if (cents(payment.amount) !== expectedCents) {
    throw createHttpError(400, "Payment amount does not match equal split");
  }

  if (cents(payment.givenAmount) < cents(payment.amount)) {
    throw createHttpError(400, "Cash given is less than the payment amount");
  }
};
```

`paymentData` থেকে Prisma row বানানোর mapping:

```ts
const toPaymentCreateData = (payment: PaymentDataInput) => ({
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

## 2.3 Order create: FULL অথবা প্রথম split payment

বর্তমান `order.create.service.ts`-এ auth, branch access, item validation ও total calculation আগের মতো থাকবে। Payment অংশে `paymentCreates` বানানোর বদলে:

1. `paymentData` array-র shape validate;
2. split হলে শুধু প্রথম payment গ্রহণ;
3. order এবং সেই payment একই Prisma create-এ save।

মূল write-এর আকৃতি:

```ts
const totalCents = cents(totalAmount);
const paymentEntries = body.paymentData;

if (paymentEntries.length !== 1) {
  throw createHttpError(
    400,
    "Create-order request must contain exactly one payment",
  );
}

const firstPayment = paymentEntries[0];

if (firstPayment.paymentType === "FULL") {
  if (cents(firstPayment.amount) !== totalCents) {
    throw createHttpError(400, "Full payment must equal the order total");
  }
} else {
  const splitCount = body.splitCount;

  if (!splitCount || splitCount < 2) {
    throw createHttpError(400, "Split count must be at least two");
  }

  validateCashSplitPayment(firstPayment, totalCents, splitCount, 1);
}

const order = await prisma.order.create({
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
      firstPayment.paymentType === "SPLIT" ? body.splitCount : null,
    paymentStatus:
      firstPayment.paymentType === "FULL" ? "paid" : "partial",
    items: {
      create: orderItemsData,
    },
    payments: {
      create: [toPaymentCreateData(firstPayment)],
    },
  },
  include: {
    ...orderUtils.buildOrderInclude(true),
    payments: true,
  },
});
```

`items`, `branchId`, `totalAmount` এবং `parsedOrderStatus`—এগুলো তোমার existing order service-এর তৈরি values। আগের payment logic-এ `paymentData` object থেকে `paymentDetails` বানানো এবং `splitPayments` map করার অংশটি আর থাকবে না।

## 2.4 পরের payment-এর endpoint

`POST /order/:id/payments` existing order load করবে, পরের `splitIndex` যাচাই করবে, তারপর একটি row insert করবে। সফল insert-এর পরে কত টাকা paid হয়েছে হিসাব করে `paymentStatus` update করবে।

```ts
export const addPaymentToOrder = async (
  orderId: number,
  body: AddOrderPaymentBody,
  authenticatedUser: AuthenticatedUser,
) => {
  // এখানে existing auth/branch-access checks যোগ করতে হবে
  if (!Number.isInteger(orderId) || orderId <= 0) {
    throw createHttpError(400, "Invalid order ID");
  }

  if (body.paymentData.length !== 1) {
    throw createHttpError(400, "Send exactly one payment per request");
  }

  return prisma.$transaction(async (tx) => {
    const order = await tx.order.findUnique({
      where: { id: orderId },
      include: { payments: true },
    });

    if (!order) {
      throw createHttpError(404, "Order not found");
    }

    if (!order.splitCount) {
      throw createHttpError(400, "Order is not a split payment");
    }

    if (order.paymentStatus.toLowerCase() === "paid") {
      throw createHttpError(409, "Order is already fully paid");
    }

    const payment = body.paymentData[0];
    const expectedIndex = order.payments.length + 1;
    const totalCents = cents(Number(order.total));

    validateCashSplitPayment(
      payment,
      totalCents,
      order.splitCount,
      expectedIndex,
    );

    await tx.orderPayment.create({
      data: {
        order: { connect: { id: order.id } },
        ...toPaymentCreateData(payment),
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
        items: true,
        payments: true,
        table: true,
      },
    });
  });
};
```

এখানে `authenticatedUser`-এর branch/tenant access check অবশ্যই existing order GET/update service-এর মতো করতে হবে; payment endpoint-এ শুধু order ID পেলেই write করতে দেওয়া যাবে না।

## 2.5 Controller ও route

`order.create.controller.ts`-এর মতো controller:

```ts
export const addOrderPaymentController = async (
  req: Request<{ id: string }, {}, AddOrderPaymentBody>,
  res: Response,
  next: NextFunction,
): Promise<void> => {
  try {
    const orderId = Number(req.params.id);
    const user = req.user as AuthenticatedUser;

    const order = await addPaymentToOrder(orderId, req.body, user);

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

`order.route.ts`-এ route যোগ হবে:

```ts
router
  .route("/:id/payments")
  .post(
    isVerifiedUser,
    resolveTenantConfig,
    order.addOrderPaymentController,
  );
```

আর `order/index.ts`-এর `order` export object-এ `addOrderPaymentController` যোগ হবে।

## 2.6 GET response formatter

Refresh-এর পরে order read করলে `payments` include করা এখন repository-তে আছে। কিন্তু `order.utils.ts`-এর `formatOrderResponse` বর্তমানে order থেকে `paymentType` বানায় এবং payment formatter-এ row-এর `paymentType` নেয় না। পরিবর্তন হবে:

```ts
// OrderResponse তৈরির সময়:
const response: OrderResponse = {
  id: order.id,
  branchId: order.branchId,
  orderNumber: order.orderNumber,
  subtotal: Number(order.subtotal),
  discount: Number(order.discount),
  tax: Number(order.tax),
  tip: Number(order.tip),
  total: Number(order.total),
  status,
  paymentStatus: order.paymentStatus,
  splitCount: order.splitCount,
  // order.paymentType আর থাকবে না
  items,
  payments: order.payments.map((payment) => ({
    id: payment.id,
    orderId: payment.orderId,
    paymentType: payment.paymentType,
    splitIndex: payment.splitIndex,
    status: payment.status,
    totalAmount: Number(payment.totalAmount),
    dueAmount: payment.dueAmount == null
      ? null
      : Number(payment.dueAmount),
    givenAmount: payment.givenAmount == null
      ? null
      : Number(payment.givenAmount),
    changeAmount: payment.changeAmount == null
      ? null
      : Number(payment.changeAmount),
    paymentMethod: payment.paymentMethod,
    currency: payment.currency,
    paidAt: payment.paidAt,
    createdAt: payment.createdAt,
    updatedAt: payment.updatedAt,
  })),
  createdAt: order.createdAt,
  updatedAt: order.updatedAt,
};
```

## 2.7 Response-এর stage

প্রথম split payment-এর পর:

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

দ্বিতীয় payment-এর পর একই `order`-এ আরেকটি payment row আসবে এবং `paymentStatus` হবে `"paid"`।

---

# ধাপ ৩: Frontend modal, API calls এবং refresh-resume

## 3.1 API service ও mutation

`services/index.ts`-এ order create-এর পাশাপাশি payment append ও order fetch থাকবে:

```ts
export const addOrder = async (orderData: OrderData) => {
  const clientId = await getClientId();
  const branchId = await cookieService.getSelectedBranchId();

  return axiosWrapper.post(
    "/order",
    {
      ...orderData,
      branchId: orderData.branchId || branchId,
    },
    {
      params: { client_id: clientId },
    },
  );
};

export const addOrderPayment = async (
  orderId: number,
  payment: PaymentData,
) => {
  return axiosWrapper.post(`/order/${orderId}/payments`, {
    paymentData: [payment],
  });
};

export const getOrderById = async (orderId: number) => {
  return axiosWrapper.get(`/order/${orderId}`);
};
```

`useBillMutations.ts`-এ `addOrderPayment` mutation যোগ হবে। গুরুত্বপূর্ণ বিষয়: প্রথম split save-কে “order paid/complete” mutation-এর মতো handle করা যাবে না—প্রথম payment-এর response-এ order এখনো `"partial"`।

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

## 3.2 Modal-এর callback: প্রত্যেক payment-এই save

`CashBillModal.tsx`-এ split calculation আগের মতোই cents-এ হবে:

```ts
const billTotalCents = calculator.finalAmountCents;
const validSplit =
  splitType === "EQUAL" &&
  Number.isInteger(splitCount) &&
  splitCount >= 2 &&
  splitCount <= billTotalCents;

const baseShare = validSplit
  ? Math.floor(billTotalCents / splitCount)
  : 0;

const extraCents = validSplit
  ? billTotalCents % splitCount
  : 0;

const getShareCents = (person: number) =>
  baseShare + (person < extraCents ? 1 : 0);

const activeShareCents = validSplit
  ? getShareCents(activePerson)
  : billTotalCents;
```

Modal-এ confirm-এর সময় **প্রতি share**-এর জন্য callback-এ `[currentPayment]` পাঠানো হবে; callback server save করবে। Save সফল হওয়ার পরেই person stage advance হবে:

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

const savedOrder = await onConfirm(
  details,
  tag as PrinterTag,
  [currentPayment],
  splitCount,
);

// API success-এর পরেই state update
setCashSplitPayments(savedOrder.payments ?? []);

if (activePerson < splitCount - 1) {
  setCurrentOrderId(savedOrder.id);
  localStorage.setItem("pendingSplitOrderId", String(savedOrder.id));

  setShowCashPaymentConfirmation?.(true);
  return;
}

// শেষ share complete
localStorage.removeItem("pendingSplitOrderId");
setSplitDoneModal(true);
```

এটা **বর্তমান modal logic-এর একটি গুরুত্বপূর্ণ পরিবর্তন**। বর্তমানে প্রথম ব্যক্তি হলে `cashSplitPayments` local state-এ জমা করে `return` হয়, API call হয় না। নতুন flow-তে সেই early return-এর আগে `onConfirm` call করে server save নিশ্চিত করতে হবে।

## 3.3 `useBillHandles`: create নাকি append তা নির্ধারণ

বর্তমান `useBillHandles.ts`-এ একবারে পুরো `splitPayments` payload তৈরি হয়। নতুন signature-এ per-payment array ও split count আসবে:

```ts
const handlePaymentConfirm = async (
  details: PaymentDetails,
  tag: PrinterTag,
  paymentData: PaymentData[],
  splitCount?: number,
): Promise<OrderResponse> => {
  const payment = paymentData[0];

  if (!payment) {
    throw new Error("Missing payment data");
  }

  if (payment.paymentType === "FULL") {
    const response = await createPaidOrderMutation.mutateAsync({
      ...buildExistingOrderFields(details),
      paymentStatus: "paid",
      paymentData: [payment],
    });

    return response.data.data.order;
  }

  if (!currentOrderId) {
    const response = await createPaidOrderMutation.mutateAsync({
      ...buildExistingOrderFields(details),
      splitCount,
      paymentData: [payment],
      paymentStatus: "partial",
    });

    const order = response.data.data.order;
    setCurrentOrderId(order.id);
    localStorage.setItem("pendingSplitOrderId", String(order.id));
    return order;
  }

  const response = await addSplitPaymentMutation.mutateAsync({
    orderId: Number(currentOrderId),
    payment,
  });

  return response.data.data.order;
};
```

`buildExistingOrderFields(details)` বলতে তোমার current `useBillHandles.ts`-এ তৈরি হওয়া `customerDetails`, `items`, `table`, `bills`, `branchId`, `date`, order number ইত্যাদি বোঝাচ্ছে। সেগুলো existing total/order-building code থেকেই নিতে হবে—নতুন helper বানানো বাধ্যতামূলক নয়।

Callback-এর return type-এ saved order ফেরত দিতে হবে, এবং `Bill.tsx`/modal wiring-এ `setCurrentOrderId`-ও pass করতে হবে। বর্তমানে `Bill.tsx` modal-এ `onConfirm={handlePaymentConfirm}` দেয়; সেই wiring থাকবে, কিন্তু callback type ও arguments বদলাবে।

## 3.4 Refresh-এর পরে resume

শুধু `activePerson` React state-এ রাখলে refresh-এ হারাবে। `localStorage`-এ order ID রাখবে, কিন্তু payment progress server থেকে নেবে:

```ts
useEffect(() => {
  const savedId = localStorage.getItem("pendingSplitOrderId");
  if (!savedId) return;

  const orderId = Number(savedId);
  if (!Number.isInteger(orderId) || orderId <= 0) {
    localStorage.removeItem("pendingSplitOrderId");
    return;
  }

  getOrderById(orderId).then((response) => {
    const order = response.data.data;

    if (order.paymentStatus === "paid") {
      localStorage.removeItem("pendingSplitOrderId");
      return;
    }

    setCurrentOrderId(order.id);
    setSplitCount(order.splitCount);
    setCashSplitPayments(order.payments);

    const completedShares = order.payments.filter(
      (payment: PaymentResponse) => payment.status === "paid",
    ).length;

    setActivePerson(completedShares);
    setPaymentType("SPLIT");
    setIsPaymentModalOpen(true);
  });
}, []);
```

Modal-টি unmount/remount হলে `splitCount`, `activePerson`, existing `payments`, `paymentType` restore করার props বা initializer লাগবে। **এগুলো server data থেকে আসতে হবে**, শুধু browser state-এ রেখে চলবে না.

## 3.5 Partial response-এ cart/receipt clear না করা

এখানে আগের outline-এ වැදগুরুত্বপূর্ণ অংশ বাদ পড়েছিল: `useBillOrderSuccess.ts`-এর `handlePaidOrderSuccess` cart clear করে, order complete দেখায়, modal বন্ধ করে। `useBillEffects.ts`-ও paid-order mutation response পেলে এই handler চালায়। First split payment-এর পর সেই final-success handler চালানো যাবে না।

শুধু পুরো amount paid হলে final success/cleanup হবে:

```ts
if (order.paymentStatus !== "paid") {
  // Order ID/progress update করো; cart/modal clear করবে না
  return;
}

// সম্পূর্ণ paid হলে তবেই:
await handlePaidOrderSuccess(response);
localStorage.removeItem("pendingSplitOrderId");
```

এছাড়া `useBillHandles.ts`-এর শেষে থাকা `clearOnComplete(dispatch)`-ও **প্রতি share-এর পরে নয়, শেষ share paid হলেই** চালাতে হবে। নইলে প্রথম ব্যক্তির পরেই cart clear হয়ে যাবে।

## 3.6 Duplicate/retry хамгаалалт

- `orderId + splitIndex` unique রাখো.
- API timeout হলে modal-কে পরের person руу advance করো না।
- Retry হলে একই `splitIndex`-এর payment ইতিমধ্যে save হয়েছে কি না backend check করবে।
- Initial order create retry-ও ঠেকাতে stable `orderNumber`/idempotency key ব্যবহার করো।
- Cash হাতে নেওয়ার পরে request fail করলে UI-তে সেই share-কে “save হয়নি—retry করুন” দেখাও; silently next person-এ যেও না।

## 3.7 Migration

Schema deploy করার আগে migration-এ:

1. `orders.split_count` যোগ করা;
2. `order_payments.payment_type`, `split_index` যোগ করা;
3. পুরোনো `orders.paymentType` থেকে existing payment rows-এ type backfill করা;
4. তারপর `orders.paymentType` drop করা।

যেসব পুরোনো order-এর কোনো payment row নেই, তাদের পুরোনো `paymentType` `order_payments`-এ copy করার row থাকবে না—migration-এ সেগুলোর policy আলাদা ঠিক করতে হবে।

### Complexity

এটা **মাঝারি complexity**: frontend modal, mutation/success handling, backend create ও add-payment API, GET response formatter, types, schema migration—সব জায়গায় coordinated change লাগে। বিশেষত প্রথম payment-এর পর cart clear না করা এবং refresh-এর পরে server থেকে সঠিক split stage restore করা খুব গুরুত্বপূর্ণ।

উপরের code blocks **payment flow-এর সব relevant integration point** দেখায়; `createOrder`-এর unrelated auth, branch, item/addon processing পুরো service হিসেবে এখানে পুনরায় ছাপাইনি—সেগুলো রেখে payment section-গুলো প্রতিস্থাপন করতে হবে।
