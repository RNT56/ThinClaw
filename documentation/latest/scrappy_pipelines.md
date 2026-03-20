# Scrappy Feature Pipelines

> For per-pipeline agent audit. Each pipeline section lists all related files across backend and frontend.

---

## 1 · Chat Inference Pipeline
End-to-end LLM chat: prompt → engine dispatch → streaming response → UI.

| Layer | Files |
|-------|-------|
| Backend core | [chat.rs](file://backend/src/chat.rs), [history.rs](file://backend/src/history.rs) |
| Inference router | [inference/mod.rs](file://backend/src/inference/mod.rs), [inference/router.rs](file://backend/src/inference/router.rs) |
| Chat providers | [chat/mod.rs](file://backend/src/inference/chat/mod.rs), [chat/local.rs](file://backend/src/inference/chat/local.rs), [chat/cloud.rs](file://backend/src/inference/chat/cloud.rs) |
| Engine backends | [engine/mod.rs](file://backend/src/engine/mod.rs), [engine_mlx.rs](file://backend/src/engine/engine_mlx.rs), [engine_llamacpp.rs](file://backend/src/engine/engine_llamacpp.rs), [engine_ollama.rs](file://backend/src/engine/engine_ollama.rs), [engine_vllm.rs](file://backend/src/engine/engine_vllm.rs) |
| Provider endpoints | [provider_endpoints.rs](file://backend/src/inference/provider_endpoints.rs) |
| Rig integration | [rig_lib/mod.rs](file://backend/src/rig_lib/mod.rs), [rig_lib/agent.rs](file://backend/src/rig_lib/agent.rs), [rig_lib/orchestrator.rs](file://backend/src/rig_lib/orchestrator.rs), [rig_lib/llama_provider.rs](file://backend/src/rig_lib/llama_provider.rs), [rig_lib/unified_provider.rs](file://backend/src/rig_lib/unified_provider.rs), [rig_lib/router.rs](file://backend/src/rig_lib/router.rs), [rig_lib/sandbox_factory.rs](file://backend/src/rig_lib/sandbox_factory.rs), [rig_lib/tool_discovery.rs](file://backend/src/rig_lib/tool_discovery.rs), [rig_lib/tool_router.rs](file://backend/src/rig_lib/tool_router.rs), [rig_lib/chromium_resolver.rs](file://backend/src/rig_lib/chromium_resolver.rs) |
| Rig tools | [rig_lib/tools/mod.rs](file://backend/src/rig_lib/tools/mod.rs), [rig_lib/tools/models.rs](file://backend/src/rig_lib/tools/models.rs), [rig_lib/tools/trusted_sources.rs](file://backend/src/rig_lib/tools/trusted_sources.rs), [rig_lib/tools/web_search.rs](file://backend/src/rig_lib/tools/web_search.rs), [rig_lib/tools/calculator_tool.rs](file://backend/src/rig_lib/tools/calculator_tool.rs), [rig_lib/tools/rag_tool.rs](file://backend/src/rig_lib/tools/rag_tool.rs), [rig_lib/tools/scrape_page.rs](file://backend/src/rig_lib/tools/scrape_page.rs), [rig_lib/tools/image_gen_tool.rs](file://backend/src/rig_lib/tools/image_gen_tool.rs) |
| Frontend core | [ChatProvider.tsx](file://frontend/src/components/chat/ChatProvider.tsx), [ChatInput.tsx](file://frontend/src/components/chat/ChatInput.tsx), [MessageBubble.tsx](file://frontend/src/components/chat/MessageBubble.tsx), [ChatView.tsx](file://frontend/src/components/chat/views/ChatView.tsx), [chat-context.tsx](file://frontend/src/components/chat/chat-context.tsx), [use-chat.ts](file://frontend/src/hooks/use-chat.ts), [SpotlightBar.tsx](file://frontend/src/components/chat/SpotlightBar.tsx), [WebSearchBubble.tsx](file://frontend/src/components/chat/WebSearchBubble.tsx) |
| Frontend layout & indicators | [ChatLayout.tsx](file://frontend/src/components/chat/ChatLayout.tsx), [Sidebar.tsx](file://frontend/src/components/chat/Sidebar.tsx), [ChatSidebar.tsx](file://frontend/src/components/chat/sidebars/ChatSidebar.tsx), [StatusIndicator.tsx](file://frontend/src/components/chat/StatusIndicator.tsx), [ThinkingDots.tsx](file://frontend/src/components/chat/ThinkingDots.tsx), [vision.ts](file://frontend/src/lib/vision.ts), [use-inference-backends.ts](file://frontend/src/hooks/use-inference-backends.ts) |

---

## 2 · Image Generation Pipeline
Text/image → diffusion model → generated image output.

| Layer | Files |
|-------|-------|
| Backend | [image_gen.rs](file://backend/src/image_gen.rs), [imagine.rs](file://backend/src/imagine.rs), [images.rs](file://backend/src/images.rs) |
| Diffusion providers | [diffusion/mod.rs](file://backend/src/inference/diffusion/mod.rs), [local.rs](file://backend/src/inference/diffusion/local.rs), [cloud_dalle.rs](file://backend/src/inference/diffusion/cloud_dalle.rs), [cloud_fal.rs](file://backend/src/inference/diffusion/cloud_fal.rs), [cloud_imagen.rs](file://backend/src/inference/diffusion/cloud_imagen.rs), [cloud_stability.rs](file://backend/src/inference/diffusion/cloud_stability.rs), [cloud_together.rs](file://backend/src/inference/diffusion/cloud_together.rs) |
| Frontend | [ImagineGeneration.tsx](file://frontend/src/components/imagine/ImagineGeneration.tsx), [ImagineGallery.tsx](file://frontend/src/components/imagine/ImagineGallery.tsx), [ImagineSidebar.tsx](file://frontend/src/components/imagine/ImagineSidebar.tsx), [index.ts](file://frontend/src/components/imagine/index.ts), [ImagineView.tsx](file://frontend/src/components/chat/views/ImagineView.tsx), [ImagineSidebarSlice.tsx](file://frontend/src/components/chat/sidebars/ImagineSidebarSlice.tsx), [imagine.ts](file://frontend/src/lib/imagine.ts), [style-library.ts](file://frontend/src/lib/style-library.ts), [prompt-enhancer.ts](file://frontend/src/lib/prompt-enhancer.ts) |

---

## 3 · Model Management Pipeline
Download, discover, configure, and switch models.

| Layer | Files |
|-------|-------|
| Backend | [model_manager.rs](file://backend/src/model_manager.rs), [hf_hub.rs](file://backend/src/hf_hub.rs), [gguf.rs](file://backend/src/gguf.rs) |
| Model discovery | [model_discovery/mod.rs](file://backend/src/inference/model_discovery/mod.rs), [classifier.rs](file://backend/src/inference/model_discovery/classifier.rs), [static_registry.rs](file://backend/src/inference/model_discovery/static_registry.rs), [types.rs](file://backend/src/inference/model_discovery/types.rs), [anthropic.rs](file://backend/src/inference/model_discovery/anthropic.rs), [openai.rs](file://backend/src/inference/model_discovery/openai.rs), [gemini.rs](file://backend/src/inference/model_discovery/gemini.rs), [groq.rs](file://backend/src/inference/model_discovery/groq.rs), [mistral.rs](file://backend/src/inference/model_discovery/mistral.rs), [cohere.rs](file://backend/src/inference/model_discovery/cohere.rs), [together.rs](file://backend/src/inference/model_discovery/together.rs), [xai.rs](file://backend/src/inference/model_discovery/xai.rs), [openrouter.rs](file://backend/src/inference/model_discovery/openrouter.rs), [elevenlabs.rs](file://backend/src/inference/model_discovery/elevenlabs.rs), [stability.rs](file://backend/src/inference/model_discovery/stability.rs) |
| Frontend | [ModelBrowser.tsx](file://frontend/src/components/settings/ModelBrowser.tsx), [HFDiscovery.tsx](file://frontend/src/components/settings/HFDiscovery.tsx), [ModelSelector.tsx](file://frontend/src/components/chat/ModelSelector.tsx), [model-library.ts](file://frontend/src/lib/model-library.ts), [model-context.tsx](file://frontend/src/components/model-context.tsx), [use-cloud-models.ts](file://frontend/src/hooks/use-cloud-models.ts) |

---

## 4 · RAG & Embeddings Pipeline
Document ingestion → chunking → embedding → vector store → retrieval.

| Layer | Files |
|-------|-------|
| Backend | [rag.rs](file://backend/src/rag.rs), [vector_store.rs](file://backend/src/vector_store.rs), [reranker.rs](file://backend/src/reranker.rs), [web_search.rs](file://backend/src/web_search.rs) |
| Embedding providers | [embedding/mod.rs](file://backend/src/inference/embedding/mod.rs), [local.rs](file://backend/src/inference/embedding/local.rs), [cloud_openai.rs](file://backend/src/inference/embedding/cloud_openai.rs), [cloud_gemini.rs](file://backend/src/inference/embedding/cloud_gemini.rs), [cloud_cohere.rs](file://backend/src/inference/embedding/cloud_cohere.rs), [cloud_voyage.rs](file://backend/src/inference/embedding/cloud_voyage.rs) |
| Frontend | [StorageTab.tsx](file://frontend/src/components/settings/StorageTab.tsx) |

---

## 5 · Voice Pipeline (STT + TTS)
Speech-to-text ↔ text-to-speech, voice wake, audio recording.

| Layer | Files |
|-------|-------|
| STT backend | [stt.rs](file://backend/src/stt.rs), [stt/mod.rs](file://backend/src/inference/stt/mod.rs), [stt/local.rs](file://backend/src/inference/stt/local.rs), [stt/cloud_openai.rs](file://backend/src/inference/stt/cloud_openai.rs), [stt/cloud_deepgram.rs](file://backend/src/inference/stt/cloud_deepgram.rs), [stt/cloud_gemini.rs](file://backend/src/inference/stt/cloud_gemini.rs) |
| TTS backend | [tts.rs](file://backend/src/tts.rs), [tts/mod.rs](file://backend/src/inference/tts/mod.rs), [tts/local.rs](file://backend/src/inference/tts/local.rs), [tts/cloud_elevenlabs.rs](file://backend/src/inference/tts/cloud_elevenlabs.rs), [tts/cloud_openai.rs](file://backend/src/inference/tts/cloud_openai.rs), [tts/cloud_gemini.rs](file://backend/src/inference/tts/cloud_gemini.rs) |
| Frontend | [VoiceWakeOverlay.tsx](file://frontend/src/components/voice/VoiceWakeOverlay.tsx), [use-audio-recorder.ts](file://frontend/src/hooks/use-audio-recorder.ts), [use-voice-wake.ts](file://frontend/src/hooks/use-voice-wake.ts) |

---

## 6 · Cloud Sync Pipeline
OAuth, encryption, snapshot, sync across cloud providers.

| Layer | Files |
|-------|-------|
| Backend core | [cloud/mod.rs](file://backend/src/cloud/mod.rs), [cloud/sync.rs](file://backend/src/cloud/sync.rs), [cloud/encryption.rs](file://backend/src/cloud/encryption.rs), [cloud/oauth.rs](file://backend/src/cloud/oauth.rs), [cloud/manifest.rs](file://backend/src/cloud/manifest.rs), [cloud/snapshot.rs](file://backend/src/cloud/snapshot.rs), [cloud/migration.rs](file://backend/src/cloud/migration.rs), [cloud/network.rs](file://backend/src/cloud/network.rs), [cloud/progress.rs](file://backend/src/cloud/progress.rs), [cloud/provider.rs](file://backend/src/cloud/provider.rs), [cloud/commands.rs](file://backend/src/cloud/commands.rs), [cloud/app_nap.rs](file://backend/src/cloud/app_nap.rs), [cloud/integration_tests.rs](file://backend/src/cloud/integration_tests.rs) |
| Cloud providers | [providers/mod.rs](file://backend/src/cloud/providers/mod.rs), [providers/gdrive.rs](file://backend/src/cloud/providers/gdrive.rs), [providers/dropbox.rs](file://backend/src/cloud/providers/dropbox.rs), [providers/icloud.rs](file://backend/src/cloud/providers/icloud.rs), [providers/onedrive.rs](file://backend/src/cloud/providers/onedrive.rs), [providers/s3.rs](file://backend/src/cloud/providers/s3.rs), [providers/sftp.rs](file://backend/src/cloud/providers/sftp.rs), [providers/webdav.rs](file://backend/src/cloud/providers/webdav.rs) |
| Frontend | [CloudSyncIndicator.tsx](file://frontend/src/components/navigation/CloudSyncIndicator.tsx), [use-cloud-status.ts](file://frontend/src/hooks/use-cloud-status.ts) |

---

## 7 · OpenClaw Bridge Pipeline (Scrappy ↔ IronClaw)
Bridges the local Scrappy GUI to the remote IronClaw agent.

| Layer | Files |
|-------|-------|
| Backend core | [openclaw/mod.rs](file://backend/src/openclaw/mod.rs), [openclaw/ironclaw_bridge.rs](file://backend/src/openclaw/ironclaw_bridge.rs), [openclaw/ironclaw_channel.rs](file://backend/src/openclaw/ironclaw_channel.rs), [openclaw/ironclaw_secrets.rs](file://backend/src/openclaw/ironclaw_secrets.rs), [openclaw/ironclaw_types.rs](file://backend/src/openclaw/ironclaw_types.rs), [openclaw/remote_proxy.rs](file://backend/src/openclaw/remote_proxy.rs), [openclaw/tool_bridge.rs](file://backend/src/openclaw/tool_bridge.rs), [openclaw/sanitizer.rs](file://backend/src/openclaw/sanitizer.rs), [openclaw/ui_types.rs](file://backend/src/openclaw/ui_types.rs), [openclaw/deploy.rs](file://backend/src/openclaw/deploy.rs), [openclaw/fleet.rs](file://backend/src/openclaw/fleet.rs), [check_skills.rs](file://backend/src/check_skills.rs) |
| Commands (RPC / gateway) | [commands/mod.rs](file://backend/src/openclaw/commands/mod.rs), [commands/rpc.rs](file://backend/src/openclaw/commands/rpc.rs), [commands/gateway.rs](file://backend/src/openclaw/commands/gateway.rs), [commands/keys.rs](file://backend/src/openclaw/commands/keys.rs), [commands/sessions.rs](file://backend/src/openclaw/commands/sessions.rs), [commands/types.rs](file://backend/src/openclaw/commands/types.rs) |
| Config (engine / identity) | [config/mod.rs](file://backend/src/openclaw/config/mod.rs), [config/engine.rs](file://backend/src/openclaw/config/engine.rs), [config/identity.rs](file://backend/src/openclaw/config/identity.rs), [config/keychain.rs](file://backend/src/openclaw/config/keychain.rs), [config/types.rs](file://backend/src/openclaw/config/types.rs) |
| Frontend core | [openclaw.ts](file://frontend/src/lib/openclaw.ts), [index.ts](file://frontend/src/components/openclaw/index.ts), [OpenClawView.tsx](file://frontend/src/components/chat/views/OpenClawView.tsx), [OpenClawSidebarSlice.tsx](file://frontend/src/components/chat/sidebars/OpenClawSidebarSlice.tsx), [use-openclaw-stream.ts](file://frontend/src/hooks/use-openclaw-stream.ts) |
| Frontend dashboard | [OpenClawDashboard.tsx](file://frontend/src/components/openclaw/OpenClawDashboard.tsx), [OpenClawChatView.tsx](file://frontend/src/components/openclaw/OpenClawChatView.tsx), [OpenClawSidebar.tsx](file://frontend/src/components/openclaw/OpenClawSidebar.tsx), [OpenClawConfig.tsx](file://frontend/src/components/openclaw/OpenClawConfig.tsx), [OpenClawDoctor.tsx](file://frontend/src/components/openclaw/OpenClawDoctor.tsx), [OpenClawCostDashboard.tsx](file://frontend/src/components/openclaw/OpenClawCostDashboard.tsx), [OpenClawEventInspector.tsx](file://frontend/src/components/openclaw/OpenClawEventInspector.tsx), [OpenClawCacheStats.tsx](file://frontend/src/components/openclaw/OpenClawCacheStats.tsx), [LiveAgentStatus.tsx](file://frontend/src/components/openclaw/LiveAgentStatus.tsx) |
| Frontend channels & routing | [OpenClawChannels.tsx](file://frontend/src/components/openclaw/OpenClawChannels.tsx), [OpenClawChannelStatus.tsx](file://frontend/src/components/openclaw/OpenClawChannelStatus.tsx), [OpenClawRouting.tsx](file://frontend/src/components/openclaw/OpenClawRouting.tsx), [OpenClawPresence.tsx](file://frontend/src/components/openclaw/OpenClawPresence.tsx) |
| Frontend brain & memory | [OpenClawBrain.tsx](file://frontend/src/components/openclaw/OpenClawBrain.tsx), [CloudBrainConfigModal.tsx](file://frontend/src/components/openclaw/CloudBrainConfigModal.tsx), [OpenClawMemory.tsx](file://frontend/src/components/openclaw/OpenClawMemory.tsx), [MemoryEditor.tsx](file://frontend/src/components/openclaw/MemoryEditor.tsx) |
| Frontend automations & hooks | [OpenClawAutomations.tsx](file://frontend/src/components/openclaw/OpenClawAutomations.tsx), [AutomationCard.tsx](file://frontend/src/components/openclaw/AutomationCard.tsx), [OpenClawHooks.tsx](file://frontend/src/components/openclaw/OpenClawHooks.tsx), [OpenClawRoutineAudit.tsx](file://frontend/src/components/openclaw/OpenClawRoutineAudit.tsx) |
| Frontend skills & plugins | [OpenClawSkills.tsx](file://frontend/src/components/openclaw/OpenClawSkills.tsx), [OpenClawPlugins.tsx](file://frontend/src/components/openclaw/OpenClawPlugins.tsx), [OpenClawToolPolicies.tsx](file://frontend/src/components/openclaw/OpenClawToolPolicies.tsx) |
| Frontend system & security | [OpenClawSystemControl.tsx](file://frontend/src/components/openclaw/OpenClawSystemControl.tsx), [ApprovalCard.tsx](file://frontend/src/components/openclaw/ApprovalCard.tsx), [SubAgentPanel.tsx](file://frontend/src/components/openclaw/SubAgentPanel.tsx) |
| Frontend deploy & pairing | [OpenClawPairing.tsx](file://frontend/src/components/openclaw/OpenClawPairing.tsx), [BootstrapModal.tsx](file://frontend/src/components/openclaw/BootstrapModal.tsx), [RemoteDeployWizard.tsx](file://frontend/src/components/openclaw/RemoteDeployWizard.tsx) |
| Frontend canvas | [canvas/index.ts](file://frontend/src/components/openclaw/canvas/index.ts), [CanvasWindow.tsx](file://frontend/src/components/openclaw/canvas/CanvasWindow.tsx), [CanvasProvider.tsx](file://frontend/src/components/openclaw/canvas/CanvasProvider.tsx), [CanvasToolbar.tsx](file://frontend/src/components/openclaw/canvas/CanvasToolbar.tsx), [CanvasPanelRenderer.tsx](file://frontend/src/components/openclaw/canvas/CanvasPanelRenderer.tsx) |
| Frontend fleet | [FleetCommandCenter.tsx](file://frontend/src/components/openclaw/fleet/FleetCommandCenter.tsx), [FleetGraph.tsx](file://frontend/src/components/openclaw/fleet/FleetGraph.tsx), [FleetTerminal.tsx](file://frontend/src/components/openclaw/fleet/FleetTerminal.tsx), [AgentNode.tsx](file://frontend/src/components/openclaw/fleet/AgentNode.tsx) |

---

## 8 · Configuration & Settings Pipeline
App config, secrets, personas, permissions, projects, integrations.

| Layer | Files |
|-------|-------|
| Backend | [config.rs](file://backend/src/config.rs), [secret_store.rs](file://backend/src/secret_store.rs), [personas.rs](file://backend/src/personas.rs), [permissions.rs](file://backend/src/permissions.rs), [projects.rs](file://backend/src/projects.rs), [templates.rs](file://backend/src/templates.rs), [file_store.rs](file://backend/src/file_store.rs), [rig_cache.rs](file://backend/src/rig_cache.rs) |
| Frontend settings | [SettingsPages.tsx](file://frontend/src/components/settings/SettingsPages.tsx), [SettingsSidebar.tsx](file://frontend/src/components/settings/SettingsSidebar.tsx), [SettingsView.tsx](file://frontend/src/components/chat/views/SettingsView.tsx), [SettingsSidebarSlice.tsx](file://frontend/src/components/chat/sidebars/SettingsSidebarSlice.tsx) |
| Frontend tabs | [SecretsTab.tsx](file://frontend/src/components/settings/SecretsTab.tsx), [PersonaTab.tsx](file://frontend/src/components/settings/PersonaTab.tsx), [PersonalizationTab.tsx](file://frontend/src/components/settings/PersonalizationTab.tsx), [InferenceModeTab.tsx](file://frontend/src/components/settings/InferenceModeTab.tsx), [ChatProviderTab.tsx](file://frontend/src/components/settings/ChatProviderTab.tsx), [GatewayTab.tsx](file://frontend/src/components/settings/GatewayTab.tsx), [McpTab.tsx](file://frontend/src/components/settings/McpTab.tsx), [SlackTab.tsx](file://frontend/src/components/settings/SlackTab.tsx), [TelegramTab.tsx](file://frontend/src/components/settings/TelegramTab.tsx) |
| Frontend projects & onboarding | [ProjectsSidebar.tsx](file://frontend/src/components/projects/ProjectsSidebar.tsx), [ProjectSettingsDialog.tsx](file://frontend/src/components/projects/ProjectSettingsDialog.tsx), [OnboardingWizard.tsx](file://frontend/src/components/onboarding/OnboardingWizard.tsx) |
| Frontend hooks & context | [config-context.tsx](file://frontend/src/components/config-context.tsx), [use-config.ts](file://frontend/src/hooks/use-config.ts), [use-projects.ts](file://frontend/src/hooks/use-projects.ts) |

---

## 9 · Sidecar & Process Management Pipeline
External process lifecycle (engine binaries, whisper, sd.cpp).

| Layer | Files |
|-------|-------|
| Backend | [sidecar.rs](file://backend/src/sidecar.rs), [process_tracker.rs](file://backend/src/process_tracker.rs), [system.rs](file://backend/src/system.rs) |
| Frontend | [ActiveEngineChip.tsx](file://frontend/src/components/settings/ActiveEngineChip.tsx), [EngineSetupBanner.tsx](file://frontend/src/components/settings/EngineSetupBanner.tsx), [useEngineSetup.ts](file://frontend/src/hooks/useEngineSetup.ts) |

---

## 10 · App Shell & Tauri Pipeline
Main app bootstrap, Tauri commands, routing, theming, shared utilities.

| Layer | Files |
|-------|-------|
| Backend | [lib.rs](file://backend/src/lib.rs), [main.rs](file://backend/src/main.rs) |
| Frontend bootstrap | [App.tsx](file://frontend/src/App.tsx), [main.tsx](file://frontend/src/main.tsx), [bindings.ts](file://frontend/src/lib/bindings.ts) |
| Frontend theming & nav | [theme-provider.tsx](file://frontend/src/components/theme-provider.tsx), [app-themes.ts](file://frontend/src/lib/app-themes.ts), [syntax-themes.ts](file://frontend/src/lib/syntax-themes.ts), [ModeNavigator.tsx](file://frontend/src/components/navigation/ModeNavigator.tsx), [UpdateChecker.tsx](file://frontend/src/components/UpdateChecker.tsx) |
| Frontend shared utilities | [utils.ts](file://frontend/src/lib/utils.ts), [types.ts](file://frontend/src/lib/types.ts), [guards.ts](file://frontend/src/lib/guards.ts), [fs-utils.ts](file://frontend/src/lib/fs-utils.ts), [use-auto-start.ts](file://frontend/src/hooks/use-auto-start.ts), [index.css](file://frontend/src/index.css) |
