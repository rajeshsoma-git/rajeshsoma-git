# Rajesh Soma

Senior Product Architect at NetApp. MS in Artificial Intelligence.

I work on agentic AI governance for enterprise applications. My focus is the boring part that decides whether these systems can be trusted in production: who approved an action, under which policy, on which version of the request, and whether that decision can be joined back to a durable record an auditor can reconstruct from later.

One example is quote-to-cash. My CognitiveCPQ work is a prototype, not deployed, and any numbers I publish from it are simulation results. I label them that way. The same approval boundary problem is relevant across the enterprise applications in my team's scope: SFDC, Oracle Integration Cloud, ERP, and SAP Service Cloud.

Here you'll find:

- My own prototype examples for a proposed way to record authorization decisions on agent tool calls, based on the shape I proposed in the OpenTelemetry GenAI semantic conventions discussion in [issue #766](https://github.com/open-telemetry/semantic-conventions-genai/issues/766). It's a proposal under discussion. It isn't an adopted OpenTelemetry convention, and the examples aren't an OpenTelemetry project.
- Participation in open standards and observability discussions on approval boundaries and audit trails

This GitHub account is personal. Nothing here is a NetApp position or product claim, and no employer code or customer detail is published here.

I'm curious how other teams handle a denied tool call. A denied call never executes, so it often gets no tool span and no record of the decision linked to the call. That's exactly the record an auditor asks for first.
