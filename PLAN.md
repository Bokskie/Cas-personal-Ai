# PLAN: Make Bokskie.AI Always Address "Cas"

## Information Gathered:
- This is a PWA chatbot called "Bokskie.AI" created by JZ for exclusive use by Cas
- Currently, many responses don't mention "Cas" by name
- The project has multiple response systems:
  1. RESPONSES database (greetings, jokes, etc.)
  2. TRANSLATIONS (welcome messages)
  3. KNOWLEDGE_BASE (facts, quotes, compliments, advice)
  4. generateSmartResponse() function
  5. Quick action functions (sendCompliment, sendAdvice, etc.)

## Plan:
Update ALL response functions and databases to always include "Cas" in the response to make her feel the chatbot is specifically talking to HER.

### File to Edit: script.js

#### Step 1: Update RESPONSES database (lines ~180-280)
- All greeting responses → Start with "Hey Cas!" or "Hi Cas!"
- All howAreYou responses → Include "Cas" 
- All identity responses → Emphasize made for Cas
- All thanks, goodbye, love, motivation, default → Start with "Cas,"

#### Step 2: Update KNOWLEDGE_BASE
- All facts → Start with "Cas, did you know..."
- All quotes → Add "Cas," prefix
- All compliments → Already personalized but ensure
- All advice → Start with "Cas,"

#### Step 3: Update generateSmartResponse() function
- All conditional responses → Add "Cas," prefix
- Make sure every response path includes "Cas"

#### Step 4: Update Quick Action Functions
- sendCompliment() → Add "Cas," prefix
- sendAdvice() → Add "Cas," prefix  
- sendMessageFromSidebar() → Add "Cas," prefix

#### Step 5: Update TRANSLATIONS
- Ensure welcome messages mention Cas properly
- Update birthday message personalization

## Dependent Files:
- script.js (main chatbot logic - only file needed)

## Followup Steps:
1. Test by chatting with the bot
2. Verify all responses include "Cas"
