```tsx
import { useChat } from "@ai-sdk/react";
import { DefaultChatTransport, type UIMessage } from "ai";
import { useEffect, useMemo, useRef, useState } from "react";
import { supabase } from "@/integrations/supabase/client";
import ReactMarkdown from "react-markdown";
import remarkGfm from "remark-gfm";
import { Prism as SyntaxHighlighter } from "react-syntax-highlighter";
import {
  Send,
  Bot,
  User as UserIcon,
  Loader2,
  Copy,
  Square,
  Mic,
} from "lucide-react";
import { toast } from "sonner";

export default function ChatWindow({
  threadId,
  initialMessages,
}: {
  threadId: string;
  initialMessages: UIMessage[];
}) {
  const [input, setInput] = useState("");
  const inputRef = useRef<HTMLTextAreaElement>(null);
  const scrollerRef = useRef<HTMLDivElement>(null);

  const transport = useMemo(
    () =>
      new DefaultChatTransport({
        api: "/api/chat",
        prepareSendMessagesRequest: async ({ messages, body }) => {
          const { data } = await supabase.auth.getSession();

          return {
            headers: data.session?.access_token
              ? {
                  Authorization: `Bearer ${data.session.access_token}`,
                }
              : {},
            body: {
              messages,
              threadId,
              ...(body ?? {}),
            },
          };
        },
      }),
    [threadId]
  );

  const { messages, sendMessage, stop, status, error } = useChat({
    id: threadId,
    messages: initialMessages,
    transport,
  });

  const isBusy =
    status === "submitted" || status === "streaming";

  useEffect(() => {
    inputRef.current?.focus();
  }, [threadId]);

  useEffect(() => {
    scrollerRef.current?.scrollTo({
      top: scrollerRef.current.scrollHeight,
      behavior: "smooth",
    });
  }, [messages, status]);

  useEffect(() => {
    if (error) toast.error(error.message);
  }, [error]);

  const submit = async () => {
    const text = input.trim();

    if (!text || isBusy) return;

    setInput("");
    await sendMessage({ text });
  };

  const startVoiceInput = () => {
    const SpeechRecognition =
      (window as any).SpeechRecognition ||
      (window as any).webkitSpeechRecognition;

    if (!SpeechRecognition) {
      toast.error("Voice input not supported");
      return;
    }

    const recognition = new SpeechRecognition();

    recognition.lang = "en-US";
    recognition.start();

    recognition.onresult = (event: any) => {
      const transcript =
        event.results[0][0].transcript;

      setInput(transcript);
    };
  };

  return (
    <div className="flex flex-col h-screen bg-background">

      <div className="border-b p-4">
        <h1 className="text-2xl font-bold">
          Menya AI
        </h1>
        <p className="text-muted-foreground">
          Ask anything. Learn anything.
        </p>
      </div>

      <div
        ref={scrollerRef}
        className="flex-1 overflow-y-auto p-6 space-y-6"
      >
        {messages.length === 0 && (
          <div className="text-center py-16">
            <Bot className="h-12 w-12 mx-auto mb-4 text-primary" />

            <h2 className="text-3xl font-bold">
              Hello 👋
            </h2>

            <p className="text-muted-foreground mt-2">
              Ask Menya AI anything
            </p>

            <div className="mt-8 flex flex-wrap justify-center gap-2">
              {[
                "Explain photosynthesis",
                "Write Python code",
                "Help me with homework",
                "Explain AI",
              ].map((prompt) => (
                <button
                  key={prompt}
                  onClick={() => setInput(prompt)}
                  className="border rounded-full px-4 py-2 hover:bg-muted"
                >
                  {prompt}
                </button>
              ))}
            </div>
          </div>
        )}

        {messages.map((message) => (
          <MessageBubble
            key={message.id}
            message={message}
          />
        ))}

        {status === "submitted" && (
          <div className="flex items-center gap-2 text-sm">
            <Loader2 className="h-4 w-4 animate-spin" />
            Thinking...
          </div>
        )}
      </div>

      <form
        onSubmit={(e) => {
          e.preventDefault();
          submit();
        }}
        className="border-t p-4 flex gap-2 items-end"
      >
        <textarea
          ref={inputRef}
          rows={1}
          value={input}
          placeholder="Message Menya AI..."
          onChange={(e) => {
            setInput(e.target.value);

            e.target.style.height = "auto";
            e.target.style.height =
              e.target.scrollHeight + "px";
          }}
          onKeyDown={(e) => {
            if (
              e.key === "Enter" &&
              !e.shiftKey
            ) {
              e.preventDefault();
              submit();
            }
          }}
          className="flex-1 resize-none rounded-lg border p-3 max-h-40"
        />

        <button
          type="button"
          onClick={startVoiceInput}
          className="h-11 w-11 border rounded-lg flex items-center justify-center"
        >
          <Mic size={18} />
        </button>

        {isBusy ? (
          <button
            type="button"
            onClick={() => stop()}
            className="h-11 w-11 bg-red-500 text-white rounded-lg flex items-center justify-center"
          >
            <Square size={18} />
          </button>
        ) : (
          <button
            type="submit"
            disabled={!input.trim()}
            className="h-11 w-11 bg-primary text-white rounded-lg flex items-center justify-center"
          >
            <Send size={18} />
          </button>
        )}
      </form>
    </div>
  );
}

function MessageBubble({
  message,
}: {
  message: UIMessage;
}) {
  const text = message.parts
    .map((p) =>
      p.type === "text"
        ? (p as any).text ?? ""
        : ""
    )
    .join("");

  const isUser = message.role === "user";

  const copyMessage = async () => {
    await navigator.clipboard.writeText(text);
    toast.success("Copied");
  };

  if (isUser) {
    return (
      <div className="flex justify-end gap-3">
        <div className="bg-primary text-white rounded-2xl p-4 max-w-[80%]">
          {text}
        </div>

        <div className="h-8 w-8 rounded-full bg-muted flex items-center justify-center">
          <UserIcon size={16} />
        </div>
      </div>
    );
  }

  return (
    <div className="flex gap-3">
      <div className="h-8 w-8 rounded-full bg-primary/20 flex items-center justify-center">
        <Bot size={16} />
      </div>

      <div className="flex-1">
        <div className="flex justify-end mb-2">
          <button
            onClick={copyMessage}
            className="p-1 hover:bg-muted rounded"
          >
            <Copy size={14} />
          </button>
        </div>

        <div className="prose dark:prose-invert max-w-none">
          <ReactMarkdown
            remarkPlugins={[remarkGfm]}
            components={{
              code({
                inline,
                className,
                children,
              }: any) {
                const match =
                  /language-(\w+)/.exec(
                    className || ""
                  );

                return !inline && match ? (
                  <SyntaxHighlighter
                    language={match[1]}
                    PreTag="div"
                  >
                    {String(children).replace(
                      /\n$/,
                      ""
                    )}
                  </SyntaxHighlighter>
                ) : (
                  <code className={className}>
                    {children}
                  </code>
                );
              },
            }}
          >
            {text}
          </ReactMarkdown>
        </div>
      </div>
    </div>
  );
}
```