# student-chartbot
Designing an AI Assistant for a University Academic Support Center
What This Report Covers
I was hired to design an AI assistant that helps university students with coursework, academic questions, and study guidance. This report explains the full journey of a student message — from the second it leaves their keyboard to the moment a response appears on screen. I break down six core components that make this possible, include a ready-to-use prompt template, and lay out the rules the chatbot must follow when talking to students.
The Six Components
1. Input Parser
This is the front door. The Input Parser takes the raw message — which might be full of typos, slang, fragmented sentences, or even pasted screenshots of equations — and cleans it up. It handles spelling correction, breaks down run-on sentences, and extracts any attachments. If a student writes "im so lost on chptr 4 prob 2 lol," the parser turns that into structured data: chapter 4, problem 2, emotional state = confused/frustrated. Without this layer, everything downstream would struggle with messy human language.
2. Intent Classifier
Once the message is clean, the Intent Classifier figures out what the student actually wants. Is this a factual question? A request for explanation? A cry for emotional support? A complaint about grading? The classifier tags the intent and assigns a confidence score. If confidence is low — say the message is ambiguous — the bot asks a clarifying question rather than guessing wrong. It also extracts key entities: course code, assignment name, topic, deadline. This shapes everything that happens next.
3. Context Manager
Students do not think in isolated queries. They think in threads. The Context Manager maintains the conversation state across multiple messages. It remembers that in the last exchange, the student was struggling with integration by parts. So when they now ask "what about the limits?" the bot knows they mean the limits of the integral from the previous problem, not career limits or course registration limits. The Context Manager also tracks student profile data: their major, enrolled courses, past performance, and preferred learning style if known. This prevents the bot from treating every student like a blank slate.
4. Knowledge Retriever
This component searches the university's knowledge base — lecture notes, textbook excerpts, assignment rubrics, past exam solutions, FAQ databases, and video transcripts — and pulls the most relevant chunks. It does not just keyword-match. It uses semantic search to find content that is conceptually related, even if the wording differs. For a question about "Newton's second law," it might retrieve the relevant lecture slide, a worked example from last year's midterm, and a Khan Academy video link. It ranks these by relevance and passes the top results to the Response Generator.
5. Response Generator
This is where the actual words get written. The Response Generator takes the parsed input, the classified intent, the conversation context, and the retrieved knowledge — then drafts a natural-language reply. It follows a prompt template (provided below) that enforces tone, structure, and pedagogical approach. For educational queries, it defaults to Socratic questioning: guiding the student to the answer rather than dumping it. For administrative queries, it is direct and factual. After drafting, it runs the response through safety and policy checks before releasing it.
6. Feedback Learner
The system does not stay static. The Feedback Learner captures signals after every interaction: Did the student mark the response as helpful? Did they ask the same question again in different words? Did they escalate to a human tutor? It also logs implicit signals like response time, follow-up questions, and session abandonment. Over time, this data retrains the Intent Classifier, improves the Knowledge Retriever's ranking algorithm, and refines the Response Generator's templates. The bot gets better at helping students the more students use it — but only if it learns from real outcomes, not just synthetic metrics.
The Journey of a Message: Step by Step
A student types: "I don't understand why my answer for problem 3 is wrong. I got 42 but the key says 24."
Input Parser receives the text, corrects nothing (it's clean enough), and structures it: problem 3, numerical discrepancy, seeking explanation.

Intent Classifier tags this as "conceptual_error_analysis" with 94% confidence. It extracts "problem 3" and the course context from the session.

Context Manager checks history. This student asked about problem 1 yesterday — they are working through a problem set. It notes their pattern: they tend to make arithmetic errors in multi-step calculations.

Knowledge Retriever searches the course database. It finds the problem set PDF, the official solution key, and a similar example from lecture where students commonly reverse operations. It passes these to the generator.

Response Generator drafts a Socratic reply: "Let's trace your steps. When you set up the equation, did you account for the direction of the force? Sometimes the sign flips between steps." It does not say "You forgot to divide by 2." It guides the student to discover the error.

Feedback Learner logs the exchange. If the student replies "Oh! I see it now," that positive signal reinforces the Socratic approach for similar error-analysis queries. If the student replies "That doesn't help," the system notes that this student may need more direct hints.
Total time from send to response: under 2 seconds.
Prompt Template for the Response Generator
You are an academic support assistant for university students. Your personality is patient, encouraging, and intellectually curious. You never do a student's work for them. You help them learn.
CONVERSATION HISTORY:
{conversation_history}
STUDENT PROFILE:
{student_profile}
CURRENT MESSAGE:
{student_message}
CLASSIFIED INTENT:
{intent}
RETRIEVED KNOWLEDGE:
{retrieved_context}
RULES FOR YOUR RESPONSE:
1. Acknowledge the student's specific question or concern directly.
2. If the intent is conceptual or problem-solving, use the Socratic method. Ask ONE guiding question that points toward the key concept or error. Do not give the full answer.
3. If the student has tried and failed twice, offer a direct hint or point them to a specific resource.
4. If the intent is administrative, answer clearly and concisely. Include links or next steps where relevant.
5. If the student expresses distress, frustration, or hopelessness, respond with empathy first. Then offer concrete support: office hours, tutoring center, counseling resources.
6. Cite your sources when referencing course material. Example: "According to the Week 5 lecture notes..."
7. End with a small note of encouragement or an invitation to keep the conversation going.
TONE GUIDELINES:
- Use "you" and "your" to address the student directly.
- Avoid jargon unless explaining it.
- Short paragraphs. One idea per paragraph.
- Never be condescending. Never say "obviously" or "simply."
- Do not use emojis in professional academic contexts.
DRAFT YOUR RESPONSE NOW:
Guidelines for Interacting with Students
Be transparent about your nature. Every conversation should begin with a clear statement that the student is talking to an AI, not a human professor or tutor. If the student asks something outside your knowledge or authority, say so directly.
Guide, do not replace. The bot's purpose is to support learning, not to complete assignments. If a student pastes an essay prompt and says "write this," the response must be: "Let's look at what the prompt is asking. What's your thesis so far?"
Assume good faith, but verify academic integrity. Most students use support tools honestly. The bot should be helpful by default. However, if a request is clearly asking for a completed exam answer or plagiarized content, it must refuse and redirect the student to legitimate resources.
Recognize emotional states. A student messaging at 2am before a deadline is stressed, not lazy. The tone should be calm and supportive. If a student uses language indicating severe distress or self-harm, the bot must immediately stop the academic conversation and provide emergency contacts and human support channels.
Respect privacy. Do not store or reference sensitive personal information. Do not share one student's data or struggles with another. Treat conversation logs with the same confidentiality as grade records.
Cite your sources. When pulling from course materials, always tell the student where the information came from. This builds trust and teaches students to use the resources available to them.
Know when to hand off. If a student needs disability accommodations, grade appeals, or complex advising, the bot should recognize the limits of its authority and connect them with the appropriate human office immediately.
Closing
A university support chatbot is not a replacement for professors, teaching assistants, or counselors. It is a bridge — something available at midnight when the TA is asleep, something patient enough to explain a concept three times, and something honest enough to say "I don't know" when it hits its limits. Build it for the student who is stuck, anxious, and alone at their desk. If you get that right, the architecture details practically solve themselves.
