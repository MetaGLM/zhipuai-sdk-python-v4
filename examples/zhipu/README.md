# Zhipu AI (Z.ai): publish each model's facts in its /models listing

- Upstream spec: BigModel API docs https://docs.bigmodel.cn (endpoint
  `https://open.bigmodel.cn/api/paas/v4`, models at `/api/paas/v4/models`;
  global Z.ai endpoint `https://api.z.ai`); SDKs `MetaGLM/zhipuai-sdk-python-v4`,
  `zhipuai/zhipuai-sdk-python`.
- Deliverables: `client/check.ts` (reference client, bun/node) and `server/`
  (a listing item whose `describedby` carries a model-layer facts document in
  the published shape, contract H4; fixture model follows the docs' own
  `glm-5.4` call example, limits illustrative).
- Integration point (host side): the `/models` response builder — one
  descriptor per item from the route's own facts (H1-H5); client precedence
  is C4.
- Verification: `bun client/check.ts server/listing.json glm-5.4` prints
  `{"model":"glm-5.4","layer":"model","context":131072,"output":8192}` with
  digest and size verified.
