```
// Smoke matte stream:

mirv_streams add baseFx mySmoke

mirv_streams edit mySmoke clientEffectTexturesAction noDraw
mirv_streams edit mySmoke worldTexturesAction mask
mirv_streams edit mySmoke skyBoxTexturesAction mask
mirv_streams edit mySmoke staticPropTexturesAction mask
mirv_streams edit mySmoke cableAction mask
mirv_streams edit mySmoke playerModelsAction mask
mirv_streams edit mySmoke weaponModelsAction mask
mirv_streams edit mySmoke statTrakAction mask
mirv_streams edit mySmoke shellModelsAction mask
mirv_streams edit mySmoke otherModelsAction mask
mirv_streams edit mySmoke decalTexturesAction mask
mirv_streams edit mySmoke effectsAction noDraw
mirv_streams edit mySmoke shellParticleAction noDraw
mirv_streams edit mySmoke otherParticleAction noDraw
mirv_streams edit mySmoke stickerAction mask
mirv_streams edit mySmoke errorMaterialAction mask
mirv_streams edit mySmoke otherAction mask
mirv_streams edit mySmoke writeZAction draw
mirv_streams edit mySmoke vguiAction noDraw

mirv_streams edit mySmoke drawHud 0
mirv_streams edit mySmoke drawViewModel 0

mirv_streams edit mySmoke actionFilter clear
mirv_streams edit mySmoke actionFilter add "particle/vistasmokev1/vistasmokev1" draw
mirv_streams edit mySmoke actionFilter add "particle/vistasmokev1/vistasmokev1_smokegrenade" draw
mirv_streams edit mySmoke actionFilter add "particle/vistasmokev1/vistasmokev1_emods" draw
mirv_streams edit mySmoke actionFilter add "particle/vistasmokev1/vistasmokev1_emods_impactdust" draw
mirv_streams edit mySmoke actionFilter add "particle/vistasmokev1/vistasmokev1_fire" draw
mirv_streams edit mySmoke actionFilter add "effects/overlaysmoke" draw
mirv_streams edit mySmoke smokeOverlayAlphaFactor 1
````