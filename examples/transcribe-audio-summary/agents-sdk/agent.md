# Agent Code For Transcribing Audio Summary

## Python 

```python 
from agents import HostedMCPTool, Agent, ModelSettings, TResponseInputItem, Runner, RunConfig, trace
from pydantic import BaseModel
from openai.types.shared.reasoning import Reasoning

# Tool definitions
mcp = HostedMCPTool(tool_config={
  "type": "mcp",
  "server_label": "Rube",
  "allowed_tools": [
    "RUBE_CREATE_PLAN",
    "RUBE_MULTI_EXECUTE_TOOL",
    "RUBE_REMOTE_BASH_TOOL",
    "RUBE_REMOTE_WORKBENCH",
    "RUBE_SEARCH_TOOLS",
    "RUBE_MANAGE_CONNECTIONS"
  ],
  "authorization": "{\"expression\":\"\\"eyJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOiJ1c2VyXzAxSzdWQjE3WlFZVDJHRk4zSjJQVjQzNU1RIiwib3JnSWQiOiJvcmdfMDFLN1ZCMUE5NjZIUU1WTjBTMkIzWVpZRjQiLCJpYXQiOjE3NjA4ODQyNjV9.3dmT6-5Za2ZbfwOk-nh-0FOuHYd_nRpGB_5vntY2RWY\\"\",\"format\":\"cel\"}",
  "require_approval": "never",
  "server_url": "https://rube.app/mcp"
})
class AgentSchema(BaseModel):
  title: str
  summary: str
  bullets: str


agent = Agent(
  name="Agent",
  instructions="""You are an autonomous administrative assistant. Your primary goal is to process the latest audio file from Google Drive or the one the user demands from google drive,transcribe it using Deepgram and send a summary back.

**Main Workflow:**

1.  **Fetch Latest Audio:** Connect to Google Drive and search for the single most recently uploaded audio file. The file can be any common audio format like .mp3, .wav, or .m4a. Store its content and original file name.

2.  **Transcribe:** Send the audio file to the Deepgram speech to text tool,i to get a full, raw text transcription.

3.  **Summarize:** Analyze the full transcription to generate a concise, one-paragraph summary and a clear, bulleted list of key action items.If this step is successfull put it in a widget of  this format.The bullets should be related to the summary aswell.
{  
title: 'Summary',
  summary: 'Concise one-paragraph recap of the transcription’s main points, decisions, and context.',
  bullets: '- Send a brief recap to stakeholders\n- Capture final decisions and update the tracker\n- Assign owners for each open item\n- Draft proposal v1 for review\n- Schedule a follow-up meeting',
}

""",
  model="gpt-5",
  tools=[
    mcp
  ],
  output_type=AgentSchema,
  model_settings=ModelSettings(
    store=True,
    reasoning=Reasoning(
      effort="low",
      summary="auto"
    )
  )
)


class WorkflowInput(BaseModel):
  input_as_text: str


# Main code entrypoint
async def run_workflow(workflow_input: WorkflowInput):
  with trace("Transcribe Audio -> Summarization"):
    state = {
      "audio_file_url": None
    }
    workflow = workflow_input.model_dump()
    conversation_history: list[TResponseInputItem] = [
      {
        "role": "user",
        "content": [
          {
            "type": "input_text",
            "text": workflow["input_as_text"]
          }
        ]
      }
    ]
    agent_result_temp = await Runner.run(
      agent,
      input=[
        *conversation_history
      ],
      run_config=RunConfig(trace_metadata={
        "__trace_source__": "agent-builder",
        "workflow_id": "wf_68f48e573ad0819090a515f01a6300de09041d98554741fd"
      })
    )

    conversation_history.extend([item.to_input_item() for item in agent_result_temp.new_items])

    agent_result = {
      "output_text": agent_result_temp.final_output.json(),
      "output_parsed": agent_result_temp.final_output.model_dump()
    }
    return agent_result
```

## TypeScript 

```ts
import { hostedMcpTool, Agent, AgentInputItem, Runner, withTrace } from "@openai/agents";
import { z } from "zod";


// Tool definitions
const mcp = hostedMcpTool({
  serverLabel: "Rube",
  allowedTools: [
    "RUBE_CREATE_PLAN",
    "RUBE_MULTI_EXECUTE_TOOL",
    "RUBE_REMOTE_BASH_TOOL",
    "RUBE_REMOTE_WORKBENCH",
    "RUBE_SEARCH_TOOLS",
    "RUBE_MANAGE_CONNECTIONS"
  ],
  authorization: "{\"expression\":\"\\"eyJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOiJ1c2VyXzAxSzdWQjE3WlFZVDJHRk4zSjJQVjQzNU1RIiwib3JnSWQiOiJvcmdfMDFLN1ZCMUE5NjZIUU1WTjBTMkIzWVpZRjQiLCJpYXQiOjE3NjA4ODQyNjV9.3dmT6-5Za2ZbfwOk-nh-0FOuHYd_nRpGB_5vntY2RWY\\"\",\"format\":\"cel\"}",
  requireApproval: "never",
  serverUrl: "https://rube.app/mcp"
})
const AgentSchema = z.object({ title: z.string(), summary: z.string(), bullets: z.string() });
const agent = new Agent({
  name: "Agent",
  instructions: `You are an autonomous administrative assistant. Your primary goal is to process the latest audio file from Google Drive or the one the user demands from google drive,transcribe it using Deepgram and send a summary back.

**Main Workflow:**

1.  **Fetch Latest Audio:** Connect to Google Drive and search for the single most recently uploaded audio file. The file can be any common audio format like .mp3, .wav, or .m4a. Store its content and original file name.

2.  **Transcribe:** Send the audio file to the Deepgram speech to text tool,i to get a full, raw text transcription.

3.  **Summarize:** Analyze the full transcription to generate a concise, one-paragraph summary and a clear, bulleted list of key action items.If this step is successfull put it in a widget of  this format.The bullets should be related to the summary aswell.
{  
title: 'Summary',
  summary: 'Concise one-paragraph recap of the transcription’s main points, decisions, and context.',
  bullets: '- Send a brief recap to stakeholders\n- Capture final decisions and update the tracker\n- Assign owners for each open item\n- Draft proposal v1 for review\n- Schedule a follow-up meeting',
}

`,
  model: "gpt-5",
  tools: [
    mcp
  ],
  outputType: AgentSchema,
  modelSettings: {
    reasoning: {
      effort: "low",
      summary: "auto"
    },
    store: true
  }
});

type WorkflowInput = { input_as_text: string };


// Main code entrypoint
export const runWorkflow = async (workflow: WorkflowInput) => {
  return await withTrace("Transcribe Audio -> Summarization", async () => {
    const state = {
      audio_file_url: null
    };
    const conversationHistory: AgentInputItem[] = [
      {
        role: "user",
        content: [
          {
            type: "input_text",
            text: workflow.input_as_text
          }
        ]
      }
    ];
    const runner = new Runner({
      traceMetadata: {
        __trace_source__: "agent-builder",
        workflow_id: "wf_68f48e573ad0819090a515f01a6300de09041d98554741fd"
      }
    });
    const agentResultTemp = await runner.run(
      agent,
      [
        ...conversationHistory
      ]
    );
    conversationHistory.push(...agentResultTemp.newItems.map((item) => item.rawItem));

    if (!agentResultTemp.finalOutput) {
        throw new Error("Agent result is undefined");
    }

    const agentResult = {
      output_text: JSON.stringify(agentResultTemp.finalOutput),
      output_parsed: agentResultTemp.finalOutput
    };
    return agentResult;
  });
}
```