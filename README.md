# FitBot - Fitness Gym Chatbot
A terminal-based Java chatbot for FitLife Gym.
No external chatbot APIs used — powered by a custom AIML rule engine.

## How to Run
```
java -jar fitness-gym-chatbot.jar
```

## How to Compile from Source
```
# Collect sources
find src/main/java -name "*.java" > sources.txt

# Compile
mkdir -p out
javac -d out @sources.txt

# Copy resources
cp -r src/main/resources/aiml out/aiml

# Package
echo "Main-Class: com.gymbot.GymChatbotApp" > manifest.txt
jar cfm fitness-gym-chatbot.jar manifest.txt -C out .

# Run
java -jar fitness-gym-chatbot.jar
```

## Project Structure
```
src/
  main/
    java/com/gymbot/
      GymChatbotApp.java        ← Main entry point (terminal UI)
      engine/
        AIMLLoader.java         ← Parses AIML XML knowledge base files
        PatternMatcher.java     ← Custom NLP keyword scoring engine
        ChatBot.java            ← Core bot logic, topic tracking
      model/
        AIMLRule.java           ← Rule data model (pattern + template)
        ChatSession.java        ← Session state (predicates, history, topic)
    resources/aiml/
      greetings.aiml            ← Greetings, help, contact, location
      membership.aiml           ← Membership plans and sign-up
      classes.aiml              ← Yoga, Zumba, HIIT, Spinning, Pilates, Boxing
      trainers.aiml             ← Personal trainers and PT sessions
      schedule.aiml             ← Gym hours and class timetable
      facilities.aiml           ← Pool, sauna, lockers, parking
      nutrition.aiml            ← Diet tips, supplements, meal plans
      pricing.aiml              ← All fees, day passes, discounts
      booking.aiml              ← How to reserve classes and PT sessions
      farewell.aiml             ← Goodbye messages

## Sample Questions to Ask
- "What membership plans do you have?"
- "How much is the monthly plan?"
- "Tell me about yoga classes"
- "What time does the gym open?"
- "I want to book a Zumba class"
- "Who are your personal trainers?"
- "I want to lose weight, any advice?"
- "Do you have a swimming pool?"
- "What discounts are available?"
- "How do I sign up?"
