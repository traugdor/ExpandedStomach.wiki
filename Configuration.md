# Configuration

The mod can be configured through the <code>expandedstomachServer.json</code> file located in your game's config folder. The following options are available:
<markdown-accessiblity-table data-catalyst="">
Setting | Description | Default
-- | -- | --
`hardcoreDeath` | If true, dying can severely reset your progress. This will immediately cut your expanded stomach size in half(to a minimum of 500), resetting a large amount of progress | false
`stomachSatLossMultiplier` | Multiplier for stomach saturation loss rate (minimum 1.0) | 1.0
`drawbackSeverity` | Multiplier for negative effects from overeating | 0.4
`fatGainRate` | Use to adjust the rate at which your character gains fat | 1.0
`fatLossRate` | Use to adjust the rate at which your character loses fat | 1.0
`strainGainRate` | Use to adjust the rate at which stomach strain increases | 1.0
`strainLossRate` | Use to adjust the rate at which stomach strain decreases | 1.0
`difficulty` | Overall difficulty setting (easy, normal, or hard) | normal
`immersiveMessages` | Enable or disable immersive message notifications | true
`debugMode` | Enable or disable debug mode | false
`bar` | Enable/disable hunger bar. Enabling disables messages. | true
`audoHideHungerBar` | Bar hides when Expanded Stomach is empty | true
`barVerticalOffset` | Manually adjust vertical position of bar relative to other bars. | 0.0
`overStuffedTimeDelay` | Delay in milliseconds before the movement speed debuff from being overstuffed starts to fade. | 60000
`overStuffedThreshold` | Percentage of stomach saturation needed to be overstuffed. | 0.9

