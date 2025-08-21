# python-developer-internship-test-8
Build a Chatbot using python
from chatterbot import ChatBot
from chatterbot.trainers import ChatterBotCorpusTrainer

# Create a new chatbot
chatbot = ChatBot('MyBot')

# Create a new trainer for the chatbot
trainer = ChatterBotCorpusTrainer(chatbot)

# Train the chatbot on the English corpus
trainer.train('chatterbot.corpus.english')

# You can also train with custom data
# trainer.train([
#     "Hi there!",
#     "Hello!",
#     "How are you?",
#     "I'm doing well, thank you.",
# ])

# Get a response to a user input
while True:
    user_input = input("You: ")
    if user_input.lower() == 'quit':
        break
    response = chatbot.get_response(user_input)
    print(f"Bot: {response}")
