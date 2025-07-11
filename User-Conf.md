<!-- Your config -->

<!-- mtoc-start -->

* [UI](#ui)

<!-- mtoc-end -->
## UI

### Catppuccin `llm.nvim` UI
> by [syw-robotics](https://github.com/syw-robotics)


![image](https://github.com/user-attachments/assets/0e3fda23-e99b-4e04-b253-95ac40f89b19)

<img alt="image" src="https://github.com/user-attachments/assets/3c5d51de-2ab1-41c9-8119-b76f3a2670ce" />


```lua
return {
  {
    "syw-robotics/llm.nvim",
    dependencies = { "nvim-lua/plenary.nvim", "MunifTanjim/nui.nvim" },
    cmd = { "LLMSessionToggle", "LLMSelectedTextHandler", "LLMAppHandler" },
    event = "VeryLazy",
    config = function()
      local Text = require("nui.text")
      local winhighlight_input = "Normal:LLMPromptNormal,FloatTitle:TelescopePromptTitle"
      local winhighlight_output = "Normal:LLMDarkNormal,FloatTitle:TelescopeResultsTitle"
      local winhighlight_history = "Normal:LLMDarkNormal,FloatTitle:TelescopePreviewTitle"
      local winhighlight_models = "Normal:LLMDarkNormal,FloatTitle:TelescopePreviewMatch"

      require("llm").setup({
        chat_ui_opts = {
          relative = "editor",
          position = "50%",
          size = { width = "85%", height = "85%" },
          input = {
            float = {
              border = { style = "solid", text = { top = Text(" User Input ") } },
              win_options = { winhighlight = winhighlight_input },
              size = { height = "10%", width = "80%" },
            },
          },
          output = {
            float = {
              border = { style = "solid", text = { top = Text(" Chat ") } },
              win_options = { winhighlight = winhighlight_output },
              size = { height = "90%", width = "80%" },
            },
          },
          history = {
            float = {
              border = { style = "solid" },
              win_options = { winhighlight = winhighlight_history },
            },
          },
          models = {
            float = {
              border = { style = "solid" },
              win_options = { winhighlight = winhighlight_models },
            },
          },
        },
      })
    end,
  },
}
```
[color scheme config](https://github.com/syw-robotics/highvim/blob/nvim/lua/plugins/colorscheme.lua) | [llm.nvim config](https://github.com/syw-robotics/highvim/blob/nvim/lua/plugins/llm-nvim.lua) | [nvim config](https://github.com/SeaHI-Robot/highvim.git)
