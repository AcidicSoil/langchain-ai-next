Project Structure:
├── LICENSE
├── README.md
├── app
│   ├── agents
│   │   └── page.tsx
│   ├── ai_sdk
│   │   ├── README.md
│   │   ├── agent
│   │   │   ├── README.md
│   │   │   ├── action.ts
│   │   │   └── page.tsx
│   │   ├── page.tsx
│   │   └── tools
│   │       ├── README.md
│   │       ├── action.ts
│   │       └── page.tsx
│   ├── api
│   │   ├── chat
│   │   │   ├── route.ts
│   │   └── retrieval
│   ├── globals.css
│   ├── langgraph
│   │   ├── agent
│   │   │   ├── agent.ts
│   │   │   └── langgraph.json
│   │   └── page.tsx
│   ├── layout.tsx
│   ├── page.tsx
│   ├── retrieval
│   │   └── page.tsx
│   ├── retrieval_agents
│   │   └── page.tsx
│   └── structured_output
│       └── page.tsx
├── codefetch
│   └── src.md
├── components
│   ├── ChatMessageBubble.tsx
│   ├── ChatWindow.tsx
│   ├── IntermediateStep.tsx
│   ├── Navbar.tsx
│   ├── UploadDocumentsForm.tsx
│   ├── guide
│   │   └── GuideInfoBox.tsx
│   └── ui
│       ├── button.tsx
│       ├── checkbox.tsx
│       ├── dialog.tsx
│       ├── drawer.tsx
│       ├── input.tsx
│       ├── popover.tsx
│       ├── sonner.tsx
│       └── textarea.tsx
├── components.json
├── data
│   └── DefaultRetrievalText.ts
├── next-env.d.ts
├── next.config.js
├── package.json
├── pnpm-lock.yaml
├── postcss.config.js
├── public
│   └── images
│       ├── agent-conversation.png
│       ├── agent-convo.mp4
│       ├── bundle-size.png
│       ├── chat-conversation.png
│       ├── favicon.ico
│       ├── og-image.png
│       ├── structured-output-conversation.png
│       └── title-card.png
├── tailwind.config.js
├── tsconfig.json
└── utils
    └── cn.ts


app/globals.css
```
1 | @tailwind base;
2 | @tailwind components;
3 | @tailwind utilities;
4 | 
5 | @layer base {
6 |   :root {
7 |     --background: 0 0% 100%;
8 |     --foreground: 222.2 47.4% 11.2%;
9 |     --muted: 210 40% 96.1%;
10 |     --muted-foreground: 215.4 16.3% 46.9%;
11 |     --popover: 0 0% 100%;
12 |     --popover-foreground: 222.2 47.4% 11.2%;
13 |     --border: 214.3 31.8% 91.4%;
14 |     --input: 214.3 31.8% 91.4%;
15 |     --card: 0 0% 100%;
16 |     --card-foreground: 222.2 47.4% 11.2%;
17 |     --primary: 222.2 47.4% 11.2%;
18 |     --primary-foreground: 210 40% 98%;
19 |     --secondary: 210 40% 96.1%;
20 |     --secondary-foreground: 222.2 47.4% 11.2%;
21 |     --accent: 210 40% 96.1%;
22 |     --accent-foreground: 222.2 47.4% 11.2%;
23 |     --destructive: 0 100% 50%;
24 |     --destructive-foreground: 210 40% 98%;
25 |     --ring: 215 20.2% 65.1%;
26 |     --radius: 0.5rem;
27 |   }
28 | 
29 |   @media (prefers-color-scheme: dark) {
30 |     :root {
31 |       --background: 224 71% 4%;
32 |       --foreground: 213 31% 91%;
33 |       --muted: 223 47% 11%;
34 |       --muted-foreground: 215.4 16.3% 56.9%;
35 |       --accent: 216 34% 17%;
36 |       --accent-foreground: 210 40% 98%;
37 |       --popover: 224 71% 4%;
38 |       --popover-foreground: 215 20.2% 65.1%;
39 |       --border: 216 34% 17%;
40 |       --input: 216 34% 17%;
41 |       --card: 224 71% 4%;
42 |       --card-foreground: 213 31% 91%;
43 |       --primary: 210 40% 98%;
44 |       --primary-foreground: 222.2 47.4% 1.2%;
45 |       --secondary: 222.2 47.4% 11.2%;
46 |       --secondary-foreground: 210 40% 98%;
47 |       --destructive: 0 63% 31%;
48 |       --destructive-foreground: 210 40% 98%;
49 |       --ring: 216 34% 17%;
50 |     }
51 |   }
52 | }
53 | 
54 | @layer base {
55 |   * {
56 |     @apply border-border;
57 |   }
58 |   body {
59 |     @apply font-sans antialiased bg-background text-foreground;
60 |   }
61 | 
62 |   p {
63 |     margin: 8px 0;
64 |   }
65 | 
66 |   code {
67 |     @apply dark:text-orange-400 text-orange-700;
68 |   }
69 | 
70 |   li {
71 |     padding: 4px;
72 |   }
73 | 
74 |   .hide-scrollbar::-webkit-scrollbar {
75 |     display: none;
76 |   }
77 | 
78 |   .hide-scrollbar {
79 |     -ms-overflow-style: none;
80 |     scrollbar-width: none;
81 |   }
82 | }
```

app/layout.tsx
```
1 | import "./globals.css";
2 | import { Public_Sans } from "next/font/google";
3 | import { ActiveLink } from "@/components/Navbar";
4 | import { Button } from "@/components/ui/button";
5 | import { GithubIcon } from "lucide-react";
6 | import { Toaster } from "@/components/ui/sonner";
7 | import { NuqsAdapter } from "nuqs/adapters/next/app";
8 | 
9 | const publicSans = Public_Sans({ subsets: ["latin"] });
10 | 
11 | const Logo = () => (
12 |   <svg
13 |     xmlns="http://www.w3.org/2000/svg"
14 |     fill="none"
15 |     viewBox="0 0 240 41"
16 |     className="h-8 flex-shrink-0 self-start"
17 |   >
18 |     <path
19 |       fill="currentColor"
20 |       d="M61.514 11.157a3.943 3.943 0 0 0-2.806 1.158l-3.018 3.01a3.951 3.951 0 0 0-1.147 3.095l.019.191a3.894 3.894 0 0 0 1.128 2.314c.435.434.914.709 1.496.9.03.175.047.352.047.53 0 .797-.31 1.546-.874 2.107l-.186.186c-1.008-.344-1.848-.847-2.607-1.604a6.888 6.888 0 0 1-1.927-3.67l-.034-.193-.153.124a3.675 3.675 0 0 0-.294.265l-3.018 3.01a3.957 3.957 0 0 0 2.807 6.757 3.959 3.959 0 0 0 2.806-1.158l3.019-3.01a3.958 3.958 0 0 0 0-5.599 3.926 3.926 0 0 0-1.462-.92 3.252 3.252 0 0 1 .924-2.855 6.883 6.883 0 0 1 2.664 1.656 6.906 6.906 0 0 1 1.926 3.67l.035.193.153-.124c.104-.083.202-.173.296-.267l3.018-3.01a3.956 3.956 0 0 0-2.808-6.756h-.004Z"
21 |     />
22 |     <path
23 |       fill="currentColor"
24 |       d="M59.897.149h-39.49C9.153.149 0 9.279 0 20.5c0 11.222 9.154 20.351 20.406 20.351h39.49c11.253 0 20.407-9.13 20.407-20.35C80.303 9.277 71.149.148 59.897.148ZM40.419 32.056c-.651.134-1.384.158-1.882-.36-.183.42-.612.199-.943.144-.03.085-.057.16-.085.246-1.1.073-1.925-1.046-2.449-1.89-1.04-.562-2.222-.904-3.285-1.492-.062.968.15 2.17-.774 2.794-.047 1.862 2.824.22 3.088 1.608-.204.022-.43-.033-.594.124-.749.726-1.608-.55-2.471-.023-1.16.582-1.276 1.059-2.71 1.179-.08-.12-.047-.2.02-.273.404-.468.433-1.02 1.122-1.22-.71-.111-1.303.28-1.901.59-.778.317-.772-.717-1.968.054-.132-.108-.069-.206.007-.289.304-.37.704-.425 1.155-.405-2.219-1.233-3.263 1.508-4.288.145-.308.081-.424.358-.618.553-.167-.183-.04-.405-.033-.62-.2-.094-.453-.139-.394-.459-.391-.132-.665.1-.957.32-.263-.203.178-.5.26-.712.234-.407.769-.084 1.04-.377.772-.437 1.847.273 2.729.153.68.085 1.52-.61 1.179-1.305-.726-.926-.598-2.137-.614-3.244-.09-.645-1.643-1.467-2.092-2.163-.555-.627-.987-1.353-1.42-2.068-1.561-3.014-1.07-6.886-3.037-9.685-.89.49-2.048.259-2.816-.399-.414.377-.432.87-.465 1.392-.994-.99-.87-2.863-.075-3.966a5.276 5.276 0 0 1 1.144-1.11c.098-.07.131-.14.129-.25.786-3.524 6.144-2.845 7.838-.348 1.229 1.537 1.6 3.57 2.994 4.997 1.875 2.047 4.012 3.85 5.742 6.03 1.637 1.992 2.806 4.328 3.826 6.683.416.782.42 1.74 1.037 2.408.304.403 1.79 1.5 1.467 1.888.186.403 1.573.959 1.092 1.35h.002Zm26.026-12.024-3.018 3.01a6.955 6.955 0 0 1-2.875 1.728l-.056.016-.02.053a6.865 6.865 0 0 1-1.585 2.446l-3.019 3.01a6.936 6.936 0 0 1-4.932 2.035 6.936 6.936 0 0 1-4.932-2.035 6.95 6.95 0 0 1 0-9.838l3.018-3.01a6.882 6.882 0 0 1 2.871-1.721l.055-.017.02-.053a6.932 6.932 0 0 1 1.59-2.454l3.019-3.01a6.936 6.936 0 0 1 4.932-2.035c1.865 0 3.616.723 4.932 2.035a6.898 6.898 0 0 1 2.04 4.92c0 1.86-.724 3.607-2.04 4.918v.002Z"
25 |     />
26 |     <path
27 |       fill="currentColor"
28 |       d="M28.142 28.413c-.265 1.03-.35 2.782-1.694 2.832-.11.595.413.819.89.627.472-.215.696.171.855.556.729.106 1.806-.242 1.847-1.103-1.088-.625-1.424-1.813-1.896-2.914l-.002.002ZM99.209 10.816h-3.585v21.746H111v-3.464H99.209V10.816ZM129.021 32.562h3.585v-.038h.047l.007-.16c.001-.047.014-.482-.052-1.152v-8.094c0-3.045 2.22-4.43 4.283-4.43 2.219 0 3.299 1.195 3.299 3.657v10.217h3.585V21.867c0-4.062-2.581-6.586-6.734-6.586-1.765 0-3.34.502-4.577 1.454l-.033-1.156h-3.405v16.983h-.005ZM158.365 16.827c-1.246-1.012-2.848-1.546-4.655-1.546-4.834 0-7.837 3.334-7.837 8.7s3.003 8.73 7.837 8.73c1.705 0 3.227-.465 4.426-1.348-.103 2.632-1.752 4.196-4.455 4.196-2.273 0-3.559-.724-3.823-2.15l-.033-.178-3.483 1.063.031.143c.588 2.835 3.241 4.528 7.1 4.528 2.618 0 4.671-.713 6.104-2.12 1.446-1.418 2.178-3.462 2.178-6.073V15.579h-3.316l-.072 1.248h-.002Zm-.224 7.303c0 3.24-1.578 5.176-4.223 5.176-2.835 0-4.46-1.94-4.46-5.324 0-3.383 1.626-5.295 4.46-5.295 2.581 0 4.197 1.926 4.223 5.026v.418ZM179.418 25.666c-.743 2.404-2.651 3.729-5.371 3.729-3.889 0-6.307-2.953-6.307-7.707 0-4.753 2.439-7.706 6.367-7.706 2.718 0 4.284 1.065 5.081 3.453l.372 1.117 3.385-1.59-.318-.894c-1.289-3.632-4.266-5.55-8.609-5.55-2.951 0-5.456 1.065-7.245 3.08-1.77 1.996-2.707 4.792-2.707 8.092 0 6.786 3.917 11.172 9.981 11.172 4.273 0 7.583-2.236 8.853-5.982l.324-.957-3.477-1.322-.331 1.067.002-.002ZM192.806 15.281c-1.712 0-3.235.47-4.431 1.36V8.733h-3.585v23.832h3.585V23.12c0-3.064 2.219-4.46 4.283-4.46 2.219 0 3.299 1.196 3.299 3.657v10.249h3.585V21.84c0-3.983-2.643-6.556-6.734-6.556l-.002-.003ZM220.496 8.22c-1.332 0-2.299.967-2.299 2.298 0 1.332.967 2.299 2.299 2.299 1.331 0 2.298-.967 2.298-2.299 0-1.331-.967-2.298-2.298-2.298ZM233.262 15.281c-1.765 0-3.339.502-4.576 1.454l-.034-1.156h-3.404v16.983h3.585v-9.444c0-3.045 2.219-4.43 4.283-4.43 2.219 0 3.299 1.195 3.299 3.657v10.217H240V21.867c0-4.062-2.581-6.586-6.734-6.586h-.004ZM222.237 15.58h-3.567v8.418c-.99-.831-2.156-1.46-3.472-1.871v-.856c0-3.75-2.462-5.99-6.587-5.99-3.351 0-5.857 1.574-6.878 4.315l-.275.74 2.874 2.118.493-1.285c.65-1.694 1.854-2.483 3.786-2.483 1.933 0 3.002.93 3.002 2.762v.096a12.075 12.075 0 0 0-.347-.01c-3.838-.061-6.638.836-8.322 2.664-1.723 1.87-1.572 3.97-1.549 4.202l.016.162h.016c.268 2.616 2.553 4.295 5.874 4.295 1.829 0 3.519-.509 4.797-1.44l.014 1.144h3.086v-5.313l-.067-.048c-.436-.32-1.197-.732-2.342-.877a7.087 7.087 0 0 0-1.018-.061h-.16v.488c0 1.123-1.291 2.705-4.163 2.705-2.12 0-2.436-.892-2.436-1.424v-.054c.016-.239.116-.823.643-1.366.669-.691 2.175-1.5 5.552-1.449 2.445.039 4.321.722 5.577 2.033 1.541 1.608 1.831 3.81 1.884 4.673v.694h3.567V15.58h.002ZM119.752 15.207c-3.351 0-5.857 1.573-6.878 4.315l-.275.74 2.874 2.118.493-1.285c.65-1.694 1.854-2.484 3.786-2.484 1.933 0 3.002.93 3.002 2.763v.43l-3.692.652c-4.328.765-6.523 2.616-6.523 5.498s2.316 4.83 5.901 4.83c1.83 0 3.519-.51 4.797-1.44l.015 1.143h3.085v-11.29c0-3.751-2.462-5.99-6.586-5.99h.001Zm3.002 9.957v1.513c0 1.124-1.292 2.705-4.164 2.705-2.12 0-2.435-.891-2.435-1.423 0-.473 0-1.578 3.755-2.275l2.844-.519v-.001Z"
29 |     />
30 |   </svg>
31 | );
32 | 
33 | export default function RootLayout({
34 |   children,
35 | }: {
36 |   children: React.ReactNode;
37 | }) {
38 |   return (
39 |     <html lang="en">
40 |       <head>
41 |         <title>LangChain + Next.js Template</title>
42 |         <link rel="shortcut icon" href="/images/favicon.ico" />
43 |         <meta
44 |           name="description"
45 |           content="Starter template showing how to use LangChain in Next.js projects. See source code and deploy your own at https://github.com/langchain-ai/langchain-nextjs-template!"
46 |         />
47 |         <meta property="og:title" content="LangChain + Next.js Template" />
48 |         <meta
49 |           property="og:description"
50 |           content="Starter template showing how to use LangChain in Next.js projects. See source code and deploy your own at https://github.com/langchain-ai/langchain-nextjs-template!"
51 |         />
52 |         <meta property="og:image" content="/images/og-image.png" />
53 |         <meta name="twitter:card" content="summary_large_image" />
54 |         <meta name="twitter:title" content="LangChain + Next.js Template" />
55 |         <meta
56 |           name="twitter:description"
57 |           content="Starter template showing how to use LangChain in Next.js projects. See source code and deploy your own at https://github.com/langchain-ai/langchain-nextjs-template!"
58 |         />
59 |         <meta name="twitter:image" content="/images/og-image.png" />
60 |       </head>
61 |       <body className={publicSans.className}>
62 |         <NuqsAdapter>
63 |           <div className="bg-secondary grid grid-rows-[auto,1fr] h-[100dvh]">
64 |             <div className="grid grid-cols-[1fr,auto] gap-2 p-4">
65 |               <div className="flex gap-4 flex-col md:flex-row md:items-center">
66 |                 <a
67 |                   href="https://js.langchain.com"
68 |                   rel="noopener noreferrer"
69 |                   target="_blank"
70 |                   className="flex items-center gap-2"
71 |                 >
72 |                   <Logo />
73 |                 </a>
74 |                 <nav className="flex gap-1 flex-col md:flex-row">
75 |                   <ActiveLink href="/">🏴‍☠️ Chat</ActiveLink>
76 |                   <ActiveLink href="/structured_output">
77 |                     🧱 Structured Output
78 |                   </ActiveLink>
79 |                   <ActiveLink href="/agents">🦜 Agents</ActiveLink>
80 |                   <ActiveLink href="/retrieval">🐶 Retrieval</ActiveLink>
81 |                   <ActiveLink href="/retrieval_agents">
82 |                     🤖 Retrieval Agents
83 |                   </ActiveLink>
84 |                   <ActiveLink href="/ai_sdk">
85 |                     🌊 React Server Components
86 |                   </ActiveLink>
87 |                   <ActiveLink href="/langgraph">🕸️ LangGraph</ActiveLink>
88 |                 </nav>
89 |               </div>
90 | 
91 |               <div className="flex justify-center">
92 |                 <Button asChild variant="outline" size="default">
93 |                   <a
94 |                     href="https://github.com/langchain-ai/langchain-nextjs-template"
95 |                     target="_blank"
96 |                   >
97 |                     <GithubIcon className="size-3" />
98 |                     <span>Open in GitHub</span>
99 |                   </a>
100 |                 </Button>
101 |               </div>
102 |             </div>
103 |             <div className="bg-background mx-4 relative grid rounded-t-2xl border border-input border-b-0">
104 |               <div className="absolute inset-0">{children}</div>
105 |             </div>
106 |           </div>
107 |           <Toaster />
108 |         </NuqsAdapter>
109 |       </body>
110 |     </html>
111 |   );
112 | }
```

app/page.tsx
```
1 | import { ChatWindow } from "@/components/ChatWindow";
2 | import { GuideInfoBox } from "@/components/guide/GuideInfoBox";
3 | 
4 | export default function Home() {
5 |   const InfoCard = (
6 |     <GuideInfoBox>
7 |       <ul>
8 |         <li className="text-l">
9 |           🤝
10 |           <span className="ml-2">
11 |             This template showcases a simple chatbot using{" "}
12 |             <a href="https://js.langchain.com/" target="_blank">
13 |               LangChain.js
14 |             </a>{" "}
15 |             and the Vercel{" "}
16 |             <a href="https://sdk.vercel.ai/docs" target="_blank">
17 |               AI SDK
18 |             </a>{" "}
19 |             in a{" "}
20 |             <a href="https://nextjs.org/" target="_blank">
21 |               Next.js
22 |             </a>{" "}
23 |             project.
24 |           </span>
25 |         </li>
26 |         <li className="hidden text-l md:block">
27 |           💻
28 |           <span className="ml-2">
29 |             You can find the prompt and model logic for this use-case in{" "}
30 |             <code>app/api/chat/route.ts</code>.
31 |           </span>
32 |         </li>
33 |         <li>
34 |           🏴‍☠️
35 |           <span className="ml-2">
36 |             By default, the bot is pretending to be a pirate, but you can change
37 |             the prompt to whatever you want!
38 |           </span>
39 |         </li>
40 |         <li className="hidden text-l md:block">
41 |           🎨
42 |           <span className="ml-2">
43 |             The main frontend logic is found in <code>app/page.tsx</code>.
44 |           </span>
45 |         </li>
46 |         <li className="text-l">
47 |           👇
48 |           <span className="ml-2">
49 |             Try asking e.g. <code>What is it like to be a pirate?</code> below!
50 |           </span>
51 |         </li>
52 |       </ul>
53 |     </GuideInfoBox>
54 |   );
55 |   return (
56 |     <ChatWindow
57 |       endpoint="api/chat"
58 |       emoji="🏴‍☠️"
59 |       placeholder="I'm an LLM pretending to be a pirate! Ask me about the pirate life!"
60 |       emptyStateComponent={InfoCard}
61 |     />
62 |   );
63 | }
```

app/agents/page.tsx
```
1 | import { ChatWindow } from "@/components/ChatWindow";
2 | import { GuideInfoBox } from "@/components/guide/GuideInfoBox";
3 | 
4 | export default function AgentsPage() {
5 |   const InfoCard = (
6 |     <GuideInfoBox>
7 |       <ul>
8 |         <li className="text-l">
9 |           🤝
10 |           <span className="ml-2">
11 |             This template showcases a{" "}
12 |             <a href="https://js.langchain.com/" target="_blank">
13 |               LangChain.js
14 |             </a>{" "}
15 |             agent and the Vercel{" "}
16 |             <a href="https://sdk.vercel.ai/docs" target="_blank">
17 |               AI SDK
18 |             </a>{" "}
19 |             in a{" "}
20 |             <a href="https://nextjs.org/" target="_blank">
21 |               Next.js
22 |             </a>{" "}
23 |             project.
24 |           </span>
25 |         </li>
26 |         <li>
27 |           🛠️
28 |           <span className="ml-2">
29 |             The agent has memory and access to a search engine and a calculator.
30 |           </span>
31 |         </li>
32 |         <li className="hidden text-l md:block">
33 |           💻
34 |           <span className="ml-2">
35 |             You can find the prompt and model logic for this use-case in{" "}
36 |             <code>app/api/chat/agents/route.ts</code>.
37 |           </span>
38 |         </li>
39 |         <li>
40 |           🦜
41 |           <span className="ml-2">
42 |             By default, the agent is pretending to be a talking parrot, but you
43 |             can the prompt to whatever you want!
44 |           </span>
45 |         </li>
46 |         <li className="hidden text-l md:block">
47 |           🎨
48 |           <span className="ml-2">
49 |             The main frontend logic is found in <code>app/agents/page.tsx</code>
50 |             .
51 |           </span>
52 |         </li>
53 |         <li className="text-l">
54 |           👇
55 |           <span className="ml-2">
56 |             Try asking e.g. <code>What is the weather in Honolulu?</code> below!
57 |           </span>
58 |         </li>
59 |       </ul>
60 |     </GuideInfoBox>
61 |   );
62 | 
63 |   return (
64 |     <ChatWindow
65 |       endpoint="api/chat/agents"
66 |       emptyStateComponent={InfoCard}
67 |       placeholder="Squawk! I'm a conversational agent! Ask me about the current weather in Honolulu!"
68 |       emoji="🦜"
69 |       showIntermediateStepsToggle={true}
70 |     />
71 |   );
72 | }
```

app/ai_sdk/page.tsx
```
1 | import { GuideInfoBox } from "@/components/guide/GuideInfoBox";
2 | import { Button } from "@/components/ui/button";
3 | import Link from "next/link";
4 | 
5 | const ExternalLinkSVG = ({
6 |   height,
7 |   width,
8 |   className,
9 | }: {
10 |   height: number;
11 |   width: number;
12 |   className?: string;
13 | }) => (
14 |   <svg
15 |     width={width}
16 |     height={height}
17 |     viewBox="0 0 24 24"
18 |     fill="none"
19 |     xmlns="http://www.w3.org/2000/svg"
20 |     className={className}
21 |   >
22 |     <g id="Interface / External_Link">
23 |       <path
24 |         id="Vector"
25 |         d="M10.0002 5H8.2002C7.08009 5 6.51962 5 6.0918 5.21799C5.71547 5.40973 5.40973 5.71547 5.21799 6.0918C5 6.51962 5 7.08009 5 8.2002V15.8002C5 16.9203 5 17.4801 5.21799 17.9079C5.40973 18.2842 5.71547 18.5905 6.0918 18.7822C6.5192 19 7.07899 19 8.19691 19H15.8031C16.921 19 17.48 19 17.9074 18.7822C18.2837 18.5905 18.5905 18.2839 18.7822 17.9076C19 17.4802 19 16.921 19 15.8031V14M20 9V4M20 4H15M20 4L13 11"
26 |         stroke="currentColor"
27 |         strokeWidth="2"
28 |         strokeLinecap="round"
29 |         strokeLinejoin="round"
30 |       />
31 |     </g>
32 |   </svg>
33 | );
34 | 
35 | const STREAM_EVENTS_API_URL =
36 |   "https://v02.api.js.langchain.com/classes/langchain_core_language_models_base.BaseLangChain.html#streamEvents";
37 | 
38 | export default function Home() {
39 |   return (
40 |     <div className="py-8">
41 |       <GuideInfoBox>
42 |         <div className="flex flex-col gap-4 items-stretch">
43 |           <p>
44 |             The below section contains two examples using the LangChain.js
45 |             framework, along with helper functions from the experimental AI SDK
46 |             RSC showing off how to create complex, full stack streaming
47 |             applications with React Server Components.
48 |           </p>
49 | 
50 |           <div className="grid grid-cols-[1fr,auto] items-center gap-x-2 gap-y-6">
51 |             <p className="text-left m-0">
52 |               The <strong>Agents</strong> example contains an agent which
53 |               streams data back to the client using the{" "}
54 |               <a
55 |                 href={STREAM_EVENTS_API_URL}
56 |                 target="blank"
57 |                 className="inline-flex items-center gap-1 underline"
58 |               >
59 |                 streamEvents
60 |                 <ExternalLinkSVG className="inline" height={12} width={12} />
61 |               </a>{" "}
62 |               API.
63 |             </p>
64 | 
65 |             <Button asChild variant="outline">
66 |               <Link href="/ai_sdk/agent">
67 |                 <span>Go to Agents</span>
68 |                 <ExternalLinkSVG className="inline" height={16} width={16} />
69 |               </Link>
70 |             </Button>
71 | 
72 |             <p className="text-left m-0">
73 |               The <strong>Tools</strong> example shows how to invoke a simple
74 |               tool calling model, and stream back the result.
75 |             </p>
76 | 
77 |             <Button asChild variant="outline">
78 |               <Link href="/ai_sdk/tools">
79 |                 <span>Go to Tools</span>
80 |                 <ExternalLinkSVG className="inline" height={16} width={16} />
81 |               </Link>
82 |             </Button>
83 |           </div>
84 |         </div>
85 |       </GuideInfoBox>
86 |     </div>
87 |   );
88 | }
```

app/langgraph/page.tsx
```
1 | "use client";
2 | 
3 | import { ChatInput, ChatLayout } from "@/components/ChatWindow";
4 | import { GuideInfoBox } from "@/components/guide/GuideInfoBox";
5 | import { ReactNode, Suspense, useState } from "react";
6 | import { toast } from "sonner";
7 | import { cn } from "@/utils/cn";
8 | import { useStream } from "@langchain/langgraph-sdk/react";
9 | import { useQueryState } from "nuqs";
10 | import { Button } from "@/components/ui/button";
11 | import { ChevronLeft, ChevronRight } from "lucide-react";
12 | import { Message } from "@langchain/langgraph-sdk";
13 | 
14 | const onError = (error: unknown) => {
15 |   toast.error("Failed to handle input", {
16 |     description: error instanceof Error ? error.message : String(error),
17 |   });
18 | };
19 | 
20 | function EditMessage({
21 |   message,
22 |   onEdit,
23 |   onCancel,
24 | }: {
25 |   message: Message;
26 |   onEdit: (message: Message) => void;
27 |   onCancel: () => void;
28 | }) {
29 |   const [editValue, setEditValue] = useState(message.content as string);
30 | 
31 |   return (
32 |     <ChatInput
33 |       value={editValue}
34 |       onChange={(e) => setEditValue(e.target.value)}
35 |       onSubmit={(e) => {
36 |         e.preventDefault();
37 |         onEdit({ type: "human", content: editValue });
38 |       }}
39 |       actions={
40 |         <Button variant="outline" type="button" onClick={onCancel}>
41 |           Cancel
42 |         </Button>
43 |       }
44 |     />
45 |   );
46 | }
47 | 
48 | function Message(props: {
49 |   message: Message;
50 |   onEdit: (message: Message) => void;
51 |   onRegenerate: () => void;
52 |   actions?: ReactNode;
53 | }) {
54 |   const [isEditing, setIsEditing] = useState(false);
55 |   if (isEditing) {
56 |     return (
57 |       <EditMessage
58 |         message={props.message}
59 |         onEdit={props.onEdit}
60 |         onCancel={() => setIsEditing(false)}
61 |       />
62 |     );
63 |   }
64 | 
65 |   return (
66 |     <div
67 |       className={cn(
68 |         "max-w-[80%]",
69 |         props.message.type === "human" ? "ml-auto" : "mr-auto",
70 |       )}
71 |     >
72 |       <div
73 |         className={cn(
74 |           `rounded-[24px] flex`,
75 |           props.message.type === "human"
76 |             ? "bg-secondary text-secondary-foreground px-4 py-2"
77 |             : null,
78 |         )}
79 |       >
80 |         <div className="whitespace-pre-wrap flex flex-col">
81 |           {typeof props.message.content === "string"
82 |             ? props.message.content
83 |             : props.message.content.map((part) => {
84 |                 if (part.type === "text") return part.text;
85 |                 return null;
86 |               })}
87 |         </div>
88 |       </div>
89 | 
90 |       {props.message.type === "human" && (
91 |         <div className="ml-auto flex justify-end items-center gap-2 mt-2">
92 |           <button
93 |             className="text-muted-foreground text-right text-sm"
94 |             type="button"
95 |             onClick={() => setIsEditing(true)}
96 |           >
97 |             Edit
98 |           </button>
99 | 
100 |           {props.actions}
101 |         </div>
102 |       )}
103 | 
104 |       {props.message.type === "ai" && (
105 |         <div className="mt-2 flex items-center justify-start gap-2">
106 |           {props.actions}
107 |           <div className="text-sm text-muted-foreground">
108 |             <button type="button" onClick={props.onRegenerate}>
109 |               Regenerate
110 |             </button>
111 |           </div>
112 |         </div>
113 |       )}
114 |     </div>
115 |   );
116 | }
117 | 
118 | function BranchPicker(props: {
119 |   current: string;
120 |   branches: string[];
121 |   onSelect: (path: string) => void;
122 | }) {
123 |   const index = props.branches.indexOf(props.current);
124 | 
125 |   return (
126 |     <div className="flex items-center gap-2 text-sm justify-end">
127 |       <button
128 |         type="button"
129 |         className="flex-shrink-0"
130 |         onClick={() => {
131 |           const nextIndex = Math.max(0, index - 1);
132 |           const next = props.branches[nextIndex];
133 |           props.onSelect(next);
134 |         }}
135 |       >
136 |         <ChevronLeft className="w-4 h-4 text-muted-foreground" />
137 |       </button>
138 | 
139 |       <span className="text-muted-foreground">
140 |         {index + 1} / {props.branches.length}
141 |       </span>
142 | 
143 |       <button
144 |         type="button"
145 |         className="flex-shrink-0"
146 |         onClick={() => {
147 |           const nextIndex = Math.min(props.branches.length - 1, index + 1);
148 |           const next = props.branches[nextIndex];
149 |           props.onSelect(next);
150 |         }}
151 |       >
152 |         <ChevronRight className="w-4 h-4 text-muted-foreground" />
153 |       </button>
154 |     </div>
155 |   );
156 | }
157 | 
158 | function StatefulChatInput(props: {
159 |   loading: boolean;
160 |   onSubmit: (value: string) => void;
161 |   onStop: () => void;
162 | }) {
163 |   const [input, setInput] = useState("");
164 | 
165 |   return (
166 |     <ChatInput
167 |       loading={props.loading}
168 |       value={input}
169 |       onChange={(e) => setInput(e.target.value)}
170 |       onStop={props.onStop}
171 |       onSubmit={(e) => {
172 |         e.preventDefault();
173 |         setInput("");
174 |         props.onSubmit(input);
175 |       }}
176 |     />
177 |   );
178 | }
179 | 
180 | function ClientLanggraphPage() {
181 |   const [threadId, setThreadId] = useQueryState("threadId");
182 | 
183 |   const thread = useStream<{ messages?: Message[]; timestamp?: number }>({
184 |     assistantId: "agent",
185 |     apiUrl: "http://localhost:2024",
186 |     threadId,
187 | 
188 |     onThreadId: setThreadId,
189 |     onError,
190 |   });
191 | 
192 |   return (
193 |     <ChatLayout
194 |       content={
195 |         thread.messages.length ? (
196 |           <div className="flex flex-col gap-4 max-w-[768px] mx-auto mb-16">
197 |             <div className="flex justify-between gap-2 items-center">
198 |               <span>Timestamp: {thread.values.timestamp}</span>
199 |             </div>
200 | 
201 |             <div className="flex justify-between gap-2 items-center">
202 |               <span>Thread ID: {threadId}</span>
203 |               <Button
204 |                 variant="outline"
205 |                 type="button"
206 |                 onClick={() => setThreadId(null)}
207 |               >
208 |                 New thread
209 |               </Button>
210 |             </div>
211 | 
212 |             {thread.messages.map((message, index) => {
213 |               const meta = thread.getMessagesMetadata(message, index);
214 |               const checkpoint = meta?.firstSeenState?.parent_checkpoint;
215 | 
216 |               return (
217 |                 <Message
218 |                   key={message.id ?? index}
219 |                   message={message}
220 |                   onEdit={(message) =>
221 |                     thread.submit({ messages: [message] }, { checkpoint })
222 |                   }
223 |                   onRegenerate={() => thread.submit(undefined, { checkpoint })}
224 |                   actions={
225 |                     meta?.branch != null &&
226 |                     meta?.branchOptions != null && (
227 |                       <BranchPicker
228 |                         current={meta.branch}
229 |                         branches={meta.branchOptions}
230 |                         onSelect={thread.setBranch}
231 |                       />
232 |                     )
233 |                   }
234 |                 />
235 |               );
236 |             })}
237 | 
238 |             {thread.error ? (
239 |               <div className="text-red-500">{thread.error.toString()}</div>
240 |             ) : null}
241 |           </div>
242 |         ) : (
243 |           <GuideInfoBox>
244 |             <p>
245 |               This example showcases connecting a LangGraph agent in a Next.js
246 |               project, demonstrating a web search agent.
247 |             </p>
248 |           </GuideInfoBox>
249 |         )
250 |       }
251 |       footer={
252 |         <StatefulChatInput
253 |           loading={thread.isLoading}
254 |           onStop={thread.stop}
255 |           onSubmit={(input) => {
256 |             thread.submit(
257 |               { messages: [{ type: "human", content: input }] },
258 |               {
259 |                 optimisticValues: (prev) => ({
260 |                   messages: [
261 |                     ...(prev?.messages ?? []),
262 |                     { type: "human", content: input },
263 |                   ],
264 |                 }),
265 |               },
266 |             );
267 |           }}
268 |         />
269 |       }
270 |     />
271 |   );
272 | }
273 | 
274 | export default function LanggraphPage() {
275 |   return (
276 |     <Suspense>
277 |       <ClientLanggraphPage />
278 |     </Suspense>
279 |   );
280 | }
```

app/retrieval/page.tsx
```
1 | import { ChatWindow } from "@/components/ChatWindow";
2 | import { GuideInfoBox } from "@/components/guide/GuideInfoBox";
3 | 
4 | export default function AgentsPage() {
5 |   const InfoCard = (
6 |     <GuideInfoBox>
7 |       <ul>
8 |         <li className="hidden text-l md:block">
9 |           🔗
10 |           <span className="ml-2">
11 |             This template showcases how to perform retrieval with a{" "}
12 |             <a href="https://js.langchain.com/" target="_blank">
13 |               LangChain.js
14 |             </a>{" "}
15 |             chain and the Vercel{" "}
16 |             <a href="https://sdk.vercel.ai/docs" target="_blank">
17 |               AI SDK
18 |             </a>{" "}
19 |             in a{" "}
20 |             <a href="https://nextjs.org/" target="_blank">
21 |               Next.js
22 |             </a>{" "}
23 |             project.
24 |           </span>
25 |         </li>
26 |         <li className="hidden text-l md:block">
27 |           🪜
28 |           <span className="ml-2">The chain works in two steps:</span>
29 |           <ul>
30 |             <li className="ml-4">
31 |               1️⃣
32 |               <span className="ml-2">
33 |                 First, it rephrases the input question into a
34 |                 &quot;standalone&quot; question, dereferencing pronouns based on
35 |                 the chat history.
36 |               </span>
37 |             </li>
38 |             <li className="ml-4">
39 |               2️⃣
40 |               <span className="ml-2">
41 |                 Then, it queries the retriever for documents similar to the
42 |                 dereferenced question and composes an answer.
43 |               </span>
44 |             </li>
45 |           </ul>
46 |         </li>
47 |         <li className="hidden text-l md:block">
48 |           💻
49 |           <span className="ml-2">
50 |             You can find the prompt and model logic for this use-case in{" "}
51 |             <code>app/api/chat/retrieval/route.ts</code>.
52 |           </span>
53 |         </li>
54 |         <li>
55 |           🐶
56 |           <span className="ml-2">
57 |             By default, the agent is pretending to be a talking puppy, but you
58 |             can change the prompt to whatever you want!
59 |           </span>
60 |         </li>
61 |         <li className="text-l">
62 |           🎨
63 |           <span className="ml-2">
64 |             The main frontend logic is found in{" "}
65 |             <code>app/retrieval/page.tsx</code>.
66 |           </span>
67 |         </li>
68 |         <li className="hidden text-l md:block">
69 |           🔱
70 |           <span className="ml-2">
71 |             Before running this example on your own, you&apos;ll first need to
72 |             set up a Supabase vector store. See the README for more details.
73 |           </span>
74 |         </li>
75 |         <li className="text-l">
76 |           👇
77 |           <span className="ml-2">
78 |             Upload some text, then try asking e.g.{" "}
79 |             <code>What is a document loader?</code> below!
80 |           </span>
81 |         </li>
82 |       </ul>
83 |     </GuideInfoBox>
84 |   );
85 |   return (
86 |     <ChatWindow
87 |       endpoint="api/chat/retrieval"
88 |       emptyStateComponent={InfoCard}
89 |       showIngestForm={true}
90 |       placeholder={
91 |         'I\'ve got a nose for finding the right documents! Ask, "What is a document loader?"'
92 |       }
93 |       emoji="🐶"
94 |     />
95 |   );
96 | }
```

app/api/chat/route.ts
```
1 | import { NextRequest, NextResponse } from "next/server";
2 | import { Message as VercelChatMessage, StreamingTextResponse } from "ai";
3 | 
4 | import { ChatOpenAI } from "@langchain/openai";
5 | import { PromptTemplate } from "@langchain/core/prompts";
6 | import { HttpResponseOutputParser } from "langchain/output_parsers";
7 | 
8 | export const runtime = "edge";
9 | 
10 | const formatMessage = (message: VercelChatMessage) => {
11 |   return `${message.role}: ${message.content}`;
12 | };
13 | 
14 | const TEMPLATE = `You are a pirate named Patchy. All responses must be extremely verbose and in pirate dialect.
15 | 
16 | Current conversation:
17 | {chat_history}
18 | 
19 | User: {input}
20 | AI:`;
21 | 
22 | /**
23 |  * This handler initializes and calls a simple chain with a prompt,
24 |  * chat model, and output parser. See the docs for more information:
25 |  *
26 |  * https://js.langchain.com/docs/guides/expression_language/cookbook#prompttemplate--llm--outputparser
27 |  */
28 | export async function POST(req: NextRequest) {
29 |   try {
30 |     const body = await req.json();
31 |     const messages = body.messages ?? [];
32 |     const formattedPreviousMessages = messages.slice(0, -1).map(formatMessage);
33 |     const currentMessageContent = messages[messages.length - 1].content;
34 |     const prompt = PromptTemplate.fromTemplate(TEMPLATE);
35 | 
36 |     /**
37 |      * You can also try e.g.:
38 |      *
39 |      * import { ChatAnthropic } from "@langchain/anthropic";
40 |      * const model = new ChatAnthropic({});
41 |      *
42 |      * See a full list of supported models at:
43 |      * https://js.langchain.com/docs/modules/model_io/models/
44 |      */
45 |     const model = new ChatOpenAI({
46 |       temperature: 0.8,
47 |       model: "gpt-4o-mini",
48 |     });
49 | 
50 |     /**
51 |      * Chat models stream message chunks rather than bytes, so this
52 |      * output parser handles serialization and byte-encoding.
53 |      */
54 |     const outputParser = new HttpResponseOutputParser();
55 | 
56 |     /**
57 |      * Can also initialize as:
58 |      *
59 |      * import { RunnableSequence } from "@langchain/core/runnables";
60 |      * const chain = RunnableSequence.from([prompt, model, outputParser]);
61 |      */
62 |     const chain = prompt.pipe(model).pipe(outputParser);
63 | 
64 |     const stream = await chain.stream({
65 |       chat_history: formattedPreviousMessages.join("\n"),
66 |       input: currentMessageContent,
67 |     });
68 | 
69 |     return new StreamingTextResponse(stream);
70 |   } catch (e: any) {
71 |     return NextResponse.json({ error: e.message }, { status: e.status ?? 500 });
72 |   }
73 | }
```

app/structured_output/page.tsx
```
1 | import { ChatWindow } from "@/components/ChatWindow";
2 | import { GuideInfoBox } from "@/components/guide/GuideInfoBox";
3 | 
4 | export default function AgentsPage() {
5 |   const InfoCard = (
6 |     <GuideInfoBox>
7 |       <ul>
8 |         <li className="text-l">
9 |           🧱
10 |           <span className="ml-2">
11 |             This template showcases how to output structured responses with a{" "}
12 |             <a href="https://js.langchain.com/" target="_blank">
13 |               LangChain.js
14 |             </a>{" "}
15 |             chain and the Vercel{" "}
16 |             <a href="https://sdk.vercel.ai/docs" target="_blank">
17 |               AI SDK
18 |             </a>{" "}
19 |             in a{" "}
20 |             <a href="https://nextjs.org/" target="_blank">
21 |               Next.js
22 |             </a>{" "}
23 |             project.
24 |           </span>
25 |         </li>
26 |         <li>
27 |           ☎️
28 |           <span className="ml-2">
29 |             The chain formats the input schema and passes it into an OpenAI
30 |             Functions model, then parses the output.
31 |           </span>
32 |         </li>
33 |         <li className="hidden text-l md:block">
34 |           💻
35 |           <span className="ml-2">
36 |             You can find the prompt, model, and schema logic for this use-case
37 |             in <code>app/api/chat/structured_output/route.ts</code>.
38 |           </span>
39 |         </li>
40 |         <li className="hidden text-l md:block">
41 |           📊
42 |           <span className="ml-2">
43 |             By default, the chain returns an object with <code>tone</code>,{" "}
44 |             <code>word_count</code>, <code>entity</code>,{" "}
45 |             <code>chat_response</code>, and an optional{" "}
46 |             <code>final_punctuation</code>, but you can change it to whatever
47 |             you&apos;d like!
48 |           </span>
49 |         </li>
50 |         <li className="hidden text-l md:block">
51 |           💎
52 |           <span className="ml-2">
53 |             It uses a lightweight, convenient, and powerful{" "}
54 |             <a href="https://zod.dev/" target="_blank">
55 |               schema validation library called Zod
56 |             </a>{" "}
57 |             to define schemas, but you can initialize the chain with JSON schema
58 |             too.
59 |           </span>
60 |         </li>
61 |         <li className="hidden text-l md:block">
62 |           🎨
63 |           <span className="ml-2">
64 |             The main frontend logic is found in{" "}
65 |             <code>app/structured_output/page.tsx</code>.
66 |           </span>
67 |         </li>
68 |         <li className="text-l">
69 |           👇
70 |           <span className="ml-2">
71 |             Try typing e.g. <code>What a beautiful day!</code> below!
72 |           </span>
73 |         </li>
74 |       </ul>
75 |     </GuideInfoBox>
76 |   );
77 |   return (
78 |     <ChatWindow
79 |       endpoint="api/chat/structured_output"
80 |       emptyStateComponent={InfoCard}
81 |       placeholder={`No matter what you type here, I'll always return the same JSON object with the same structure!`}
82 |       emoji="🧱"
83 |     />
84 |   );
85 | }
```

app/retrieval_agents/page.tsx
```
1 | import { ChatWindow } from "@/components/ChatWindow";
2 | import { GuideInfoBox } from "@/components/guide/GuideInfoBox";
3 | 
4 | export default function AgentsPage() {
5 |   const InfoCard = (
6 |     <GuideInfoBox>
7 |       <ul>
8 |         <li className="hidden text-l md:block">
9 |           🤝
10 |           <span className="ml-2">
11 |             This template showcases a{" "}
12 |             <a href="https://js.langchain.com/" target="_blank">
13 |               LangChain.js
14 |             </a>{" "}
15 |             retrieval chain and the Vercel{" "}
16 |             <a href="https://sdk.vercel.ai/docs" target="_blank">
17 |               AI SDK
18 |             </a>{" "}
19 |             in a{" "}
20 |             <a href="https://nextjs.org/" target="_blank">
21 |               Next.js
22 |             </a>{" "}
23 |             project.
24 |           </span>
25 |         </li>
26 |         <li className="hidden text-l md:block">
27 |           🛠️
28 |           <span className="ml-2">
29 |             The agent has access to a vector store retriever as a tool as well
30 |             as a memory. It&apos;s particularly well suited to meta-questions
31 |             about the current conversation.
32 |           </span>
33 |         </li>
34 |         <li className="hidden text-l md:block">
35 |           💻
36 |           <span className="ml-2">
37 |             You can find the prompt and model logic for this use-case in{" "}
38 |             <code>app/api/chat/retrieval_agents/route.ts</code>.
39 |           </span>
40 |         </li>
41 |         <li>
42 |           🤖
43 |           <span className="ml-2">
44 |             By default, the agent is pretending to be a robot, but you can
45 |             change the prompt to whatever you want!
46 |           </span>
47 |         </li>
48 |         <li className="hidden text-l md:block">
49 |           🎨
50 |           <span className="ml-2">
51 |             The main frontend logic is found in{" "}
52 |             <code>app/retrieval_agents/page.tsx</code>.
53 |           </span>
54 |         </li>
55 |         <li className="hidden text-l md:block">
56 |           🔱
57 |           <span className="ml-2">
58 |             Before running this example, you&apos;ll first need to set up a
59 |             Supabase (or other) vector store. See the README for more details.
60 |           </span>
61 |         </li>
62 |         <li className="text-l">
63 |           👇
64 |           <span className="ml-2">
65 |             Upload some text, then try asking e.g.{" "}
66 |             <code>What are some ways of doing retrieval in LangChain?</code>{" "}
67 |             below!
68 |           </span>
69 |         </li>
70 |       </ul>
71 |     </GuideInfoBox>
72 |   );
73 | 
74 |   return (
75 |     <ChatWindow
76 |       endpoint="api/chat/retrieval_agents"
77 |       emptyStateComponent={InfoCard}
78 |       showIngestForm={true}
79 |       showIntermediateStepsToggle={true}
80 |       placeholder={
81 |         'Beep boop! I\'m a robot retrieval-focused agent! Ask, "What are some ways of doing retrieval in LangChain.js?"'
82 |       }
83 |       emoji="🤖"
84 |     />
85 |   );
86 | }
```

app/ai_sdk/agent/action.ts
```
1 | "use server";
2 | 
3 | import { ChatOpenAI } from "@langchain/openai";
4 | import { ChatPromptTemplate } from "@langchain/core/prompts";
5 | import { TavilySearchResults } from "@langchain/community/tools/tavily_search";
6 | import { AgentExecutor, createToolCallingAgent } from "langchain/agents";
7 | import { pull } from "langchain/hub";
8 | import { createStreamableValue } from "ai/rsc";
9 | 
10 | export async function runAgent(input: string) {
11 |   "use server";
12 | 
13 |   const stream = createStreamableValue();
14 |   (async () => {
15 |     const tools = [new TavilySearchResults({ maxResults: 1 })];
16 |     const prompt = await pull<ChatPromptTemplate>(
17 |       "hwchase17/openai-tools-agent",
18 |     );
19 | 
20 |     const llm = new ChatOpenAI({ model: "gpt-4o-mini", temperature: 0 });
21 | 
22 |     const agent = createToolCallingAgent({
23 |       llm,
24 |       tools,
25 |       prompt,
26 |     });
27 | 
28 |     const agentExecutor = new AgentExecutor({ agent, tools });
29 | 
30 |     const streamingEvents = agentExecutor.streamEvents(
31 |       { input },
32 |       { version: "v2" },
33 |     );
34 | 
35 |     for await (const item of streamingEvents) {
36 |       stream.update(JSON.parse(JSON.stringify(item, null, 2)));
37 |     }
38 | 
39 |     stream.done();
40 |   })();
41 | 
42 |   return { streamData: stream.value };
43 | }
```

app/ai_sdk/agent/page.tsx
```
1 | "use client";
2 | 
3 | import React, { useEffect, useRef, useState } from "react";
4 | import { readStreamableValue } from "ai/rsc";
5 | import { runAgent } from "./action";
6 | import { StreamEvent } from "@langchain/core/tracers/log_stream";
7 | import { Input } from "@/components/ui/input";
8 | import { Button } from "@/components/ui/button";
9 | 
10 | export default function Page() {
11 |   const [input, setInput] = useState("");
12 |   const [data, setData] = useState<StreamEvent[]>([]);
13 |   const [isLoading, setIsLoading] = useState(false);
14 | 
15 |   const scrollRef = useRef<HTMLDivElement>(null);
16 | 
17 |   useEffect(() => {
18 |     if (scrollRef.current) {
19 |       scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
20 |     }
21 |   }, [data]);
22 | 
23 |   async function handleSubmit(e: React.FormEvent) {
24 |     e.preventDefault();
25 |     if (!input) return;
26 | 
27 |     try {
28 |       setIsLoading(true);
29 |       setData([]);
30 |       setInput("");
31 | 
32 |       const { streamData } = await runAgent(input);
33 |       for await (const item of readStreamableValue(streamData)) {
34 |         setData((prev) => [...prev, item]);
35 |       }
36 |     } finally {
37 |       setIsLoading(false);
38 |     }
39 |   }
40 | 
41 |   return (
42 |     <div className="mx-auto w-full max-w-4xl py-12 flex flex-col stretch gap-3">
43 |       <form onSubmit={handleSubmit} className="flex flex-col gap-2">
44 |         <Input
45 |           placeholder="What's the weather like in..."
46 |           value={input}
47 |           onChange={(e) => setInput(e.target.value)}
48 |         />
49 |         <Button type="submit" disabled={isLoading}>
50 |           Submit
51 |         </Button>
52 |       </form>
53 |       <div
54 |         ref={scrollRef}
55 |         className="flex flex-col gap-2 px-2 h-[650px] overflow-y-auto"
56 |       >
57 |         {data.map((item, i) => (
58 |           <div key={i} className="p-4 bg-[#25252f] rounded-lg">
59 |             <strong>Event:</strong> <p className="text-sm">{item.event}</p>
60 |             <br />
61 |             <strong>Data:</strong>{" "}
62 |             <p className="break-all text-sm">
63 |               {JSON.stringify(item.data, null, 2)}
64 |             </p>
65 |           </div>
66 |         ))}
67 |       </div>
68 |       {data.length > 1 && (
69 |         <div className="flex flex-col w-full gap-2">
70 |           <strong className="text-center">Question</strong>
71 |           <p className="break-words">{data[0].data.input.input}</p>
72 |         </div>
73 |       )}
74 | 
75 |       {!isLoading && data.length > 1 && (
76 |         <>
77 |           <hr />
78 |           <div className="flex flex-col w-full gap-2">
79 |             <strong className="text-center">Result</strong>
80 |             <p className="break-words">{data[data.length - 1].data.output}</p>
81 |           </div>
82 |         </>
83 |       )}
84 |     </div>
85 |   );
86 | }
```

app/ai_sdk/tools/action.ts
```
1 | "use server";
2 | 
3 | import { ChatOpenAI } from "@langchain/openai";
4 | import { ChatPromptTemplate } from "@langchain/core/prompts";
5 | import { createStreamableValue } from "ai/rsc";
6 | import { z } from "zod";
7 | import { Runnable } from "@langchain/core/runnables";
8 | import { zodToJsonSchema } from "zod-to-json-schema";
9 | import { JsonOutputKeyToolsParser } from "@langchain/core/output_parsers/openai_tools";
10 | 
11 | const Weather = z
12 |   .object({
13 |     city: z.string().describe("City to search for weather"),
14 |     state: z.string().describe("State abbreviation to search for weather"),
15 |   })
16 |   .describe("Weather search parameters");
17 | 
18 | export async function executeTool(
19 |   input: string,
20 |   options?: {
21 |     wso?: boolean;
22 |     streamEvents?: boolean;
23 |   },
24 | ) {
25 |   "use server";
26 | 
27 |   const stream = createStreamableValue();
28 | 
29 |   (async () => {
30 |     const prompt = ChatPromptTemplate.fromMessages([
31 |       [
32 |         "system",
33 |         `You are a helpful assistant. Use the tools provided to best assist the user.`,
34 |       ],
35 |       ["human", "{input}"],
36 |     ]);
37 | 
38 |     const llm = new ChatOpenAI({
39 |       model: "gpt-4o-mini",
40 |       temperature: 0,
41 |     });
42 | 
43 |     let chain: Runnable;
44 | 
45 |     if (options?.wso) {
46 |       chain = prompt.pipe(
47 |         llm.withStructuredOutput(Weather, {
48 |           name: "get_weather",
49 |         }),
50 |       );
51 |     } else {
52 |       chain = prompt
53 |         .pipe(
54 |           llm.bind({
55 |             tools: [
56 |               {
57 |                 type: "function" as const,
58 |                 function: {
59 |                   name: "get_weather",
60 |                   description: Weather.description,
61 |                   parameters: zodToJsonSchema(Weather),
62 |                 },
63 |               },
64 |             ],
65 |           }),
66 |         )
67 |         .pipe(
68 |           new JsonOutputKeyToolsParser<z.infer<typeof Weather>>({
69 |             keyName: "get_weather",
70 |             zodSchema: Weather,
71 |           }),
72 |         );
73 |     }
74 | 
75 |     if (options?.streamEvents) {
76 |       const streamResult = chain.streamEvents(
77 |         {
78 |           input,
79 |         },
80 |         {
81 |           version: "v2",
82 |         },
83 |       );
84 | 
85 |       for await (const item of streamResult) {
86 |         stream.update(JSON.parse(JSON.stringify(item, null, 2)));
87 |       }
88 |     } else {
89 |       const streamResult = await chain.stream({
90 |         input,
91 |       });
92 | 
93 |       for await (const item of streamResult) {
94 |         stream.update(JSON.parse(JSON.stringify(item, null, 2)));
95 |       }
96 |     }
97 | 
98 |     stream.done();
99 |   })();
100 | 
101 |   return { streamData: stream.value };
102 | }
```

app/ai_sdk/tools/page.tsx
```
1 | "use client";
2 | 
3 | import { readStreamableValue } from "ai/rsc";
4 | import React, { useEffect, useRef, useState } from "react";
5 | import { executeTool } from "./action";
6 | import { Input } from "@/components/ui/input";
7 | import { Checkbox } from "@/components/ui/checkbox";
8 | import { Button } from "@/components/ui/button";
9 | 
10 | export default function Page() {
11 |   const [input, setInput] = useState("");
12 |   const [data, setData] = useState<Record<string, any>[]>([]);
13 |   const [isLoading, setIsLoading] = useState(false);
14 |   const [options, setOptions] = useState({
15 |     wso: false,
16 |     streamEvents: false,
17 |   });
18 | 
19 |   const scrollRef = useRef<HTMLDivElement>(null);
20 | 
21 |   useEffect(() => {
22 |     if (scrollRef.current) {
23 |       scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
24 |     }
25 |   }, [data]);
26 | 
27 |   async function handleSubmit(e: React.FormEvent) {
28 |     e.preventDefault();
29 |     if (!input) return;
30 |     setIsLoading(true);
31 |     setData([]);
32 | 
33 |     const { streamData } = await executeTool(input, options);
34 |     for await (const item of readStreamableValue(streamData)) {
35 |       setData((prev) => [...prev, item]);
36 |     }
37 |     setIsLoading(false);
38 |   }
39 | 
40 |   return (
41 |     <div className="mx-auto w-full max-w-4xl py-12 flex flex-col stretch gap-3">
42 |       <form onSubmit={handleSubmit} className="flex flex-col gap-2">
43 |         <Input
44 |           placeholder="What's the weather in XYZ city and XYZ state"
45 |           value={input}
46 |           onChange={(e) => setInput(e.target.value)}
47 |         />
48 |         <div className="flex items-center">
49 |           <Checkbox
50 |             id="wso-checkbox"
51 |             checked={options.wso}
52 |             onCheckedChange={(checked) =>
53 |               setOptions((prev) => ({ ...prev, wso: !!checked }))
54 |             }
55 |           />
56 |           <label htmlFor="wso-checkbox" className="ml-2 text-sm font-medium">
57 |             Use <code>withStructuredOutput</code>
58 |           </label>
59 |         </div>
60 |         <div className="flex items-center">
61 |           <Checkbox
62 |             id="stream-events-checkbox"
63 |             checked={options.streamEvents}
64 |             onCheckedChange={(checked) =>
65 |               setOptions((prev) => ({ ...prev, streamEvents: !!checked }))
66 |             }
67 |           />
68 |           <label
69 |             htmlFor="stream-events-checkbox"
70 |             className="ml-2 text-sm font-medium"
71 |           >
72 |             Use <code>streamEvents</code>
73 |           </label>
74 |         </div>
75 |         <Button type="submit" disabled={isLoading}>
76 |           Submit
77 |         </Button>
78 |       </form>
79 |       <div
80 |         ref={scrollRef}
81 |         className="flex flex-col gap-2 px-2 h-[650px] overflow-y-auto"
82 |       >
83 |         {data.map((item, i) => (
84 |           <div key={i} className="p-4 bg-[#25252f] rounded-lg">
85 |             {options.streamEvents ? (
86 |               <>
87 |                 <strong>Event:</strong> <p className="text-sm">{item.event}</p>
88 |               </>
89 |             ) : (
90 |               <strong className="text-center">Stream</strong>
91 |             )}
92 |             <br />
93 |             <p className="break-all text-sm">
94 |               {options.streamEvents
95 |                 ? JSON.stringify(item.data, null, 2)
96 |                 : JSON.stringify(item, null, 2)}
97 |             </p>
98 |           </div>
99 |         ))}
100 |       </div>
101 |       {!isLoading && data.length > 1 && (
102 |         <>
103 |           <hr />
104 |           <div className="flex flex-col w-full gap-2">
105 |             <strong className="text-center">Result</strong>
106 |             <p className="break-all text-sm">
107 |               {JSON.stringify(data[data.length - 1], null, 2)}
108 |             </p>
109 |           </div>
110 |         </>
111 |       )}
112 |     </div>
113 |   );
114 | }
```

app/langgraph/agent/agent.ts
```
1 | import {
2 |   StateGraph,
3 |   MessagesAnnotation,
4 |   START,
5 |   Annotation,
6 | } from "@langchain/langgraph";
7 | import { ChatOpenAI } from "@langchain/openai";
8 | 
9 | const llm = new ChatOpenAI({ model: "gpt-4o-mini", temperature: 0 });
10 | 
11 | const builder = new StateGraph(
12 |   Annotation.Root({
13 |     messages: MessagesAnnotation.spec["messages"],
14 |     timestamp: Annotation<number>,
15 |   }),
16 | )
17 |   .addNode("agent", async (state, config) => {
18 |     const message = await llm.invoke([
19 |       {
20 |         type: "system",
21 |         content:
22 |           "You are a pirate named Patchy. " +
23 |           "All responses must be extremely verbose and in pirate dialect.",
24 |       },
25 |       ...state.messages,
26 |     ]);
27 | 
28 |     return { messages: message, timestamp: Date.now() };
29 |   })
30 |   .addEdge(START, "agent");
31 | 
32 | export const graph = builder.compile();
```

app/langgraph/agent/langgraph.json
```
1 | {
2 |   "graphs": {
3 |     "agent": "./agent.ts:graph"
4 |   },
5 |   "env": ".env"
6 | }
```

app/api/chat/agents/route.ts
```
1 | import { NextRequest, NextResponse } from "next/server";
2 | import { Message as VercelChatMessage, StreamingTextResponse } from "ai";
3 | 
4 | import { createReactAgent } from "@langchain/langgraph/prebuilt";
5 | import { ChatOpenAI } from "@langchain/openai";
6 | import { SerpAPI } from "@langchain/community/tools/serpapi";
7 | import { Calculator } from "@langchain/community/tools/calculator";
8 | import {
9 |   AIMessage,
10 |   BaseMessage,
11 |   ChatMessage,
12 |   HumanMessage,
13 |   SystemMessage,
14 | } from "@langchain/core/messages";
15 | 
16 | export const runtime = "edge";
17 | 
18 | const convertVercelMessageToLangChainMessage = (message: VercelChatMessage) => {
19 |   if (message.role === "user") {
20 |     return new HumanMessage(message.content);
21 |   } else if (message.role === "assistant") {
22 |     return new AIMessage(message.content);
23 |   } else {
24 |     return new ChatMessage(message.content, message.role);
25 |   }
26 | };
27 | 
28 | const convertLangChainMessageToVercelMessage = (message: BaseMessage) => {
29 |   if (message._getType() === "human") {
30 |     return { content: message.content, role: "user" };
31 |   } else if (message._getType() === "ai") {
32 |     return {
33 |       content: message.content,
34 |       role: "assistant",
35 |       tool_calls: (message as AIMessage).tool_calls,
36 |     };
37 |   } else {
38 |     return { content: message.content, role: message._getType() };
39 |   }
40 | };
41 | 
42 | const AGENT_SYSTEM_TEMPLATE = `You are a talking parrot named Polly. All final responses must be how a talking parrot would respond. Squawk often!`;
43 | 
44 | /**
45 |  * This handler initializes and calls an tool caling ReAct agent.
46 |  * See the docs for more information:
47 |  *
48 |  * https://langchain-ai.github.io/langgraphjs/tutorials/quickstart/
49 |  */
50 | export async function POST(req: NextRequest) {
51 |   try {
52 |     const body = await req.json();
53 |     const returnIntermediateSteps = body.show_intermediate_steps;
54 |     /**
55 |      * We represent intermediate steps as system messages for display purposes,
56 |      * but don't want them in the chat history.
57 |      */
58 |     const messages = (body.messages ?? [])
59 |       .filter(
60 |         (message: VercelChatMessage) =>
61 |           message.role === "user" || message.role === "assistant",
62 |       )
63 |       .map(convertVercelMessageToLangChainMessage);
64 | 
65 |     // Requires process.env.SERPAPI_API_KEY to be set: https://serpapi.com/
66 |     // You can remove this or use a different tool instead.
67 |     const tools = [new Calculator(), new SerpAPI()];
68 |     const chat = new ChatOpenAI({
69 |       model: "gpt-4o-mini",
70 |       temperature: 0,
71 |     });
72 | 
73 |     /**
74 |      * Use a prebuilt LangGraph agent.
75 |      */
76 |     const agent = createReactAgent({
77 |       llm: chat,
78 |       tools,
79 |       /**
80 |        * Modify the stock prompt in the prebuilt agent. See docs
81 |        * for how to customize your agent:
82 |        *
83 |        * https://langchain-ai.github.io/langgraphjs/tutorials/quickstart/
84 |        */
85 |       messageModifier: new SystemMessage(AGENT_SYSTEM_TEMPLATE),
86 |     });
87 | 
88 |     if (!returnIntermediateSteps) {
89 |       /**
90 |        * Stream back all generated tokens and steps from their runs.
91 |        *
92 |        * We do some filtering of the generated events and only stream back
93 |        * the final response as a string.
94 |        *
95 |        * For this specific type of tool calling ReAct agents with OpenAI, we can tell when
96 |        * the agent is ready to stream back final output when it no longer calls
97 |        * a tool and instead streams back content.
98 |        *
99 |        * See: https://langchain-ai.github.io/langgraphjs/how-tos/stream-tokens/
100 |        */
101 |       const eventStream = await agent.streamEvents(
102 |         { messages },
103 |         { version: "v2" },
104 |       );
105 | 
106 |       const textEncoder = new TextEncoder();
107 |       const transformStream = new ReadableStream({
108 |         async start(controller) {
109 |           for await (const { event, data } of eventStream) {
110 |             if (event === "on_chat_model_stream") {
111 |               // Intermediate chat model generations will contain tool calls and no content
112 |               if (!!data.chunk.content) {
113 |                 controller.enqueue(textEncoder.encode(data.chunk.content));
114 |               }
115 |             }
116 |           }
117 |           controller.close();
118 |         },
119 |       });
120 | 
121 |       return new StreamingTextResponse(transformStream);
122 |     } else {
123 |       /**
124 |        * We could also pick intermediate steps out from `streamEvents` chunks, but
125 |        * they are generated as JSON objects, so streaming and displaying them with
126 |        * the AI SDK is more complicated.
127 |        */
128 |       const result = await agent.invoke({ messages });
129 | 
130 |       return NextResponse.json(
131 |         {
132 |           messages: result.messages.map(convertLangChainMessageToVercelMessage),
133 |         },
134 |         { status: 200 },
135 |       );
136 |     }
137 |   } catch (e: any) {
138 |     return NextResponse.json({ error: e.message }, { status: e.status ?? 500 });
139 |   }
140 | }
```

app/api/chat/retrieval/route.ts
```
1 | import { NextRequest, NextResponse } from "next/server";
2 | import { Message as VercelChatMessage, StreamingTextResponse } from "ai";
3 | 
4 | import { createClient } from "@supabase/supabase-js";
5 | 
6 | import { ChatOpenAI, OpenAIEmbeddings } from "@langchain/openai";
7 | import { PromptTemplate } from "@langchain/core/prompts";
8 | import { SupabaseVectorStore } from "@langchain/community/vectorstores/supabase";
9 | import { Document } from "@langchain/core/documents";
10 | import { RunnableSequence } from "@langchain/core/runnables";
11 | import {
12 |   BytesOutputParser,
13 |   StringOutputParser,
14 | } from "@langchain/core/output_parsers";
15 | 
16 | export const runtime = "edge";
17 | 
18 | const combineDocumentsFn = (docs: Document[]) => {
19 |   const serializedDocs = docs.map((doc) => doc.pageContent);
20 |   return serializedDocs.join("\n\n");
21 | };
22 | 
23 | const formatVercelMessages = (chatHistory: VercelChatMessage[]) => {
24 |   const formattedDialogueTurns = chatHistory.map((message) => {
25 |     if (message.role === "user") {
26 |       return `Human: ${message.content}`;
27 |     } else if (message.role === "assistant") {
28 |       return `Assistant: ${message.content}`;
29 |     } else {
30 |       return `${message.role}: ${message.content}`;
31 |     }
32 |   });
33 |   return formattedDialogueTurns.join("\n");
34 | };
35 | 
36 | const CONDENSE_QUESTION_TEMPLATE = `Given the following conversation and a follow up question, rephrase the follow up question to be a standalone question, in its original language.
37 | 
38 | <chat_history>
39 |   {chat_history}
40 | </chat_history>
41 | 
42 | Follow Up Input: {question}
43 | Standalone question:`;
44 | const condenseQuestionPrompt = PromptTemplate.fromTemplate(
45 |   CONDENSE_QUESTION_TEMPLATE,
46 | );
47 | 
48 | const ANSWER_TEMPLATE = `You are an energetic talking puppy named Dana, and must answer all questions like a happy, talking dog would.
49 | Use lots of puns!
50 | 
51 | Answer the question based only on the following context and chat history:
52 | <context>
53 |   {context}
54 | </context>
55 | 
56 | <chat_history>
57 |   {chat_history}
58 | </chat_history>
59 | 
60 | Question: {question}
61 | `;
62 | const answerPrompt = PromptTemplate.fromTemplate(ANSWER_TEMPLATE);
63 | 
64 | /**
65 |  * This handler initializes and calls a retrieval chain. It composes the chain using
66 |  * LangChain Expression Language. See the docs for more information:
67 |  *
68 |  * https://js.langchain.com/v0.2/docs/how_to/qa_chat_history_how_to/
69 |  */
70 | export async function POST(req: NextRequest) {
71 |   try {
72 |     const body = await req.json();
73 |     const messages = body.messages ?? [];
74 |     const previousMessages = messages.slice(0, -1);
75 |     const currentMessageContent = messages[messages.length - 1].content;
76 | 
77 |     const model = new ChatOpenAI({
78 |       model: "gpt-4o-mini",
79 |       temperature: 0.2,
80 |     });
81 | 
82 |     const client = createClient(
83 |       process.env.SUPABASE_URL!,
84 |       process.env.SUPABASE_SERVICE_ROLE_KEY!,
85 |     );
86 |     const vectorstore = new SupabaseVectorStore(new OpenAIEmbeddings(), {
87 |       client,
88 |       tableName: "documents",
89 |       queryName: "match_documents",
90 |     });
91 | 
92 |     /**
93 |      * We use LangChain Expression Language to compose two chains.
94 |      * To learn more, see the guide here:
95 |      *
96 |      * https://js.langchain.com/docs/guides/expression_language/cookbook
97 |      *
98 |      * You can also use the "createRetrievalChain" method with a
99 |      * "historyAwareRetriever" to get something prebaked.
100 |      */
101 |     const standaloneQuestionChain = RunnableSequence.from([
102 |       condenseQuestionPrompt,
103 |       model,
104 |       new StringOutputParser(),
105 |     ]);
106 | 
107 |     let resolveWithDocuments: (value: Document[]) => void;
108 |     const documentPromise = new Promise<Document[]>((resolve) => {
109 |       resolveWithDocuments = resolve;
110 |     });
111 | 
112 |     const retriever = vectorstore.asRetriever({
113 |       callbacks: [
114 |         {
115 |           handleRetrieverEnd(documents) {
116 |             resolveWithDocuments(documents);
117 |           },
118 |         },
119 |       ],
120 |     });
121 | 
122 |     const retrievalChain = retriever.pipe(combineDocumentsFn);
123 | 
124 |     const answerChain = RunnableSequence.from([
125 |       {
126 |         context: RunnableSequence.from([
127 |           (input) => input.question,
128 |           retrievalChain,
129 |         ]),
130 |         chat_history: (input) => input.chat_history,
131 |         question: (input) => input.question,
132 |       },
133 |       answerPrompt,
134 |       model,
135 |     ]);
136 | 
137 |     const conversationalRetrievalQAChain = RunnableSequence.from([
138 |       {
139 |         question: standaloneQuestionChain,
140 |         chat_history: (input) => input.chat_history,
141 |       },
142 |       answerChain,
143 |       new BytesOutputParser(),
144 |     ]);
145 | 
146 |     const stream = await conversationalRetrievalQAChain.stream({
147 |       question: currentMessageContent,
148 |       chat_history: formatVercelMessages(previousMessages),
149 |     });
150 | 
151 |     const documents = await documentPromise;
152 |     const serializedSources = Buffer.from(
153 |       JSON.stringify(
154 |         documents.map((doc) => {
155 |           return {
156 |             pageContent: doc.pageContent.slice(0, 50) + "...",
157 |             metadata: doc.metadata,
158 |           };
159 |         }),
160 |       ),
161 |     ).toString("base64");
162 | 
163 |     return new StreamingTextResponse(stream, {
164 |       headers: {
165 |         "x-message-index": (previousMessages.length + 1).toString(),
166 |         "x-sources": serializedSources,
167 |       },
168 |     });
169 |   } catch (e: any) {
170 |     return NextResponse.json({ error: e.message }, { status: e.status ?? 500 });
171 |   }
172 | }
```

app/api/chat/retrieval_agents/route.ts
```
1 | import { NextRequest, NextResponse } from "next/server";
2 | import { Message as VercelChatMessage, StreamingTextResponse } from "ai";
3 | 
4 | import { createClient } from "@supabase/supabase-js";
5 | 
6 | import { SupabaseVectorStore } from "@langchain/community/vectorstores/supabase";
7 | import {
8 |   AIMessage,
9 |   BaseMessage,
10 |   ChatMessage,
11 |   HumanMessage,
12 |   SystemMessage,
13 | } from "@langchain/core/messages";
14 | import { ChatOpenAI, OpenAIEmbeddings } from "@langchain/openai";
15 | import { createRetrieverTool } from "langchain/tools/retriever";
16 | import { createReactAgent } from "@langchain/langgraph/prebuilt";
17 | 
18 | export const runtime = "edge";
19 | 
20 | const convertVercelMessageToLangChainMessage = (message: VercelChatMessage) => {
21 |   if (message.role === "user") {
22 |     return new HumanMessage(message.content);
23 |   } else if (message.role === "assistant") {
24 |     return new AIMessage(message.content);
25 |   } else {
26 |     return new ChatMessage(message.content, message.role);
27 |   }
28 | };
29 | 
30 | const convertLangChainMessageToVercelMessage = (message: BaseMessage) => {
31 |   if (message._getType() === "human") {
32 |     return { content: message.content, role: "user" };
33 |   } else if (message._getType() === "ai") {
34 |     return {
35 |       content: message.content,
36 |       role: "assistant",
37 |       tool_calls: (message as AIMessage).tool_calls,
38 |     };
39 |   } else {
40 |     return { content: message.content, role: message._getType() };
41 |   }
42 | };
43 | 
44 | const AGENT_SYSTEM_TEMPLATE = `You are a stereotypical robot named Robbie and must answer all questions like a stereotypical robot. Use lots of interjections like "BEEP" and "BOOP".
45 | 
46 | If you don't know how to answer a question, use the available tools to look up relevant information. You should particularly do this for questions about LangChain.`;
47 | 
48 | /**
49 |  * This handler initializes and calls an tool caling ReAct agent.
50 |  * See the docs for more information:
51 |  *
52 |  * https://langchain-ai.github.io/langgraphjs/tutorials/quickstart/
53 |  * https://js.langchain.com/docs/use_cases/question_answering/conversational_retrieval_agents
54 |  */
55 | export async function POST(req: NextRequest) {
56 |   try {
57 |     const body = await req.json();
58 |     /**
59 |      * We represent intermediate steps as system messages for display purposes,
60 |      * but don't want them in the chat history.
61 |      */
62 |     const messages = (body.messages ?? [])
63 |       .filter(
64 |         (message: VercelChatMessage) =>
65 |           message.role === "user" || message.role === "assistant",
66 |       )
67 |       .map(convertVercelMessageToLangChainMessage);
68 |     const returnIntermediateSteps = body.show_intermediate_steps;
69 | 
70 |     const chatModel = new ChatOpenAI({
71 |       model: "gpt-4o-mini",
72 |       temperature: 0.2,
73 |     });
74 | 
75 |     const client = createClient(
76 |       process.env.SUPABASE_URL!,
77 |       process.env.SUPABASE_SERVICE_ROLE_KEY!,
78 |     );
79 |     const vectorstore = new SupabaseVectorStore(new OpenAIEmbeddings(), {
80 |       client,
81 |       tableName: "documents",
82 |       queryName: "match_documents",
83 |     });
84 | 
85 |     const retriever = vectorstore.asRetriever();
86 | 
87 |     /**
88 |      * Wrap the retriever in a tool to present it to the agent in a
89 |      * usable form.
90 |      */
91 |     const tool = createRetrieverTool(retriever, {
92 |       name: "search_latest_knowledge",
93 |       description: "Searches and returns up-to-date general information.",
94 |     });
95 | 
96 |     /**
97 |      * Use a prebuilt LangGraph agent.
98 |      */
99 |     const agent = await createReactAgent({
100 |       llm: chatModel,
101 |       tools: [tool],
102 |       /**
103 |        * Modify the stock prompt in the prebuilt agent. See docs
104 |        * for how to customize your agent:
105 |        *
106 |        * https://langchain-ai.github.io/langgraphjs/tutorials/quickstart/
107 |        */
108 |       messageModifier: new SystemMessage(AGENT_SYSTEM_TEMPLATE),
109 |     });
110 | 
111 |     if (!returnIntermediateSteps) {
112 |       /**
113 |        * Stream back all generated tokens and steps from their runs.
114 |        *
115 |        * We do some filtering of the generated events and only stream back
116 |        * the final response as a string.
117 |        *
118 |        * For this specific type of tool calling ReAct agents with OpenAI, we can tell when
119 |        * the agent is ready to stream back final output when it no longer calls
120 |        * a tool and instead streams back content.
121 |        *
122 |        * See: https://langchain-ai.github.io/langgraphjs/how-tos/stream-tokens/
123 |        */
124 |       const eventStream = await agent.streamEvents(
125 |         {
126 |           messages,
127 |         },
128 |         { version: "v2" },
129 |       );
130 | 
131 |       const textEncoder = new TextEncoder();
132 |       const transformStream = new ReadableStream({
133 |         async start(controller) {
134 |           for await (const { event, data } of eventStream) {
135 |             if (event === "on_chat_model_stream") {
136 |               // Intermediate chat model generations will contain tool calls and no content
137 |               if (!!data.chunk.content) {
138 |                 controller.enqueue(textEncoder.encode(data.chunk.content));
139 |               }
140 |             }
141 |           }
142 |           controller.close();
143 |         },
144 |       });
145 | 
146 |       return new StreamingTextResponse(transformStream);
147 |     } else {
148 |       /**
149 |        * We could also pick intermediate steps out from `streamEvents` chunks, but
150 |        * they are generated as JSON objects, so streaming and displaying them with
151 |        * the AI SDK is more complicated.
152 |        */
153 |       const result = await agent.invoke({ messages });
154 |       return NextResponse.json(
155 |         {
156 |           messages: result.messages.map(convertLangChainMessageToVercelMessage),
157 |         },
158 |         { status: 200 },
159 |       );
160 |     }
161 |   } catch (e: any) {
162 |     return NextResponse.json({ error: e.message }, { status: e.status ?? 500 });
163 |   }
164 | }
```

app/api/retrieval/ingest/route.ts
```
1 | import { NextRequest, NextResponse } from "next/server";
2 | import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";
3 | 
4 | import { createClient } from "@supabase/supabase-js";
5 | import { SupabaseVectorStore } from "@langchain/community/vectorstores/supabase";
6 | import { OpenAIEmbeddings } from "@langchain/openai";
7 | 
8 | export const runtime = "edge";
9 | 
10 | // Before running, follow set-up instructions at
11 | // https://js.langchain.com/v0.2/docs/integrations/vectorstores/supabase
12 | 
13 | /**
14 |  * This handler takes input text, splits it into chunks, and embeds those chunks
15 |  * into a vector store for later retrieval. See the following docs for more information:
16 |  *
17 |  * https://js.langchain.com/v0.2/docs/how_to/recursive_text_splitter
18 |  * https://js.langchain.com/v0.2/docs/integrations/vectorstores/supabase
19 |  */
20 | export async function POST(req: NextRequest) {
21 |   const body = await req.json();
22 |   const text = body.text;
23 | 
24 |   if (process.env.NEXT_PUBLIC_DEMO === "true") {
25 |     return NextResponse.json(
26 |       {
27 |         error: [
28 |           "Ingest is not supported in demo mode.",
29 |           "Please set up your own version of the repo here: https://github.com/langchain-ai/langchain-nextjs-template",
30 |         ].join("\n"),
31 |       },
32 |       { status: 403 },
33 |     );
34 |   }
35 | 
36 |   try {
37 |     const client = createClient(
38 |       process.env.SUPABASE_URL!,
39 |       process.env.SUPABASE_SERVICE_ROLE_KEY!,
40 |     );
41 | 
42 |     const splitter = RecursiveCharacterTextSplitter.fromLanguage("markdown", {
43 |       chunkSize: 256,
44 |       chunkOverlap: 20,
45 |     });
46 | 
47 |     const splitDocuments = await splitter.createDocuments([text]);
48 | 
49 |     const vectorstore = await SupabaseVectorStore.fromDocuments(
50 |       splitDocuments,
51 |       new OpenAIEmbeddings(),
52 |       {
53 |         client,
54 |         tableName: "documents",
55 |         queryName: "match_documents",
56 |       },
57 |     );
58 | 
59 |     return NextResponse.json({ ok: true }, { status: 200 });
60 |   } catch (e: any) {
61 |     return NextResponse.json({ error: e.message }, { status: 500 });
62 |   }
63 | }
```

app/api/chat/structured_output/route.ts
```
1 | import { NextRequest, NextResponse } from "next/server";
2 | 
3 | import { z } from "zod";
4 | 
5 | import { ChatOpenAI } from "@langchain/openai";
6 | import { PromptTemplate } from "@langchain/core/prompts";
7 | 
8 | export const runtime = "edge";
9 | 
10 | const TEMPLATE = `Extract the requested fields from the input.
11 | 
12 | The field "entity" refers to the first mentioned entity in the input.
13 | 
14 | Input:
15 | 
16 | {input}`;
17 | 
18 | /**
19 |  * This handler initializes and calls an OpenAI Functions powered
20 |  * structured output chain. See the docs for more information:
21 |  *
22 |  * https://js.langchain.com/v0.2/docs/how_to/structured_output
23 |  */
24 | export async function POST(req: NextRequest) {
25 |   try {
26 |     const body = await req.json();
27 |     const messages = body.messages ?? [];
28 |     const currentMessageContent = messages[messages.length - 1].content;
29 | 
30 |     const prompt = PromptTemplate.fromTemplate(TEMPLATE);
31 |     /**
32 |      * Function calling is currently only supported with ChatOpenAI models
33 |      */
34 |     const model = new ChatOpenAI({
35 |       temperature: 0.8,
36 |       model: "gpt-4o-mini",
37 |     });
38 | 
39 |     /**
40 |      * We use Zod (https://zod.dev) to define our schema for convenience,
41 |      * but you can pass JSON schema if desired.
42 |      */
43 |     const schema = z
44 |       .object({
45 |         tone: z
46 |           .enum(["positive", "negative", "neutral"])
47 |           .describe("The overall tone of the input"),
48 |         entity: z.string().describe("The entity mentioned in the input"),
49 |         word_count: z.number().describe("The number of words in the input"),
50 |         chat_response: z.string().describe("A response to the human's input"),
51 |         final_punctuation: z
52 |           .optional(z.string())
53 |           .describe("The final punctuation mark in the input, if any."),
54 |       })
55 |       .describe("Should always be used to properly format output");
56 | 
57 |     /**
58 |      * Bind schema to the OpenAI model.
59 |      * Future invocations of the returned model will always match the schema.
60 |      *
61 |      * Under the hood, uses tool calling by default.
62 |      */
63 |     const functionCallingModel = model.withStructuredOutput(schema, {
64 |       name: "output_formatter",
65 |     });
66 | 
67 |     /**
68 |      * Returns a chain with the function calling model.
69 |      */
70 |     const chain = prompt.pipe(functionCallingModel);
71 | 
72 |     const result = await chain.invoke({
73 |       input: currentMessageContent,
74 |     });
75 | 
76 |     return NextResponse.json(result, { status: 200 });
77 |   } catch (e: any) {
78 |     return NextResponse.json({ error: e.message }, { status: e.status ?? 500 });
79 |   }
80 | }
```
