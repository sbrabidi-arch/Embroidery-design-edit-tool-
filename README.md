# Embroidery-design-edit-tool-
Editing steech.class DesignCanvas(context: Context, attrs: AttributeSet) : View(context, attrs) {      var stitches: List&lt;Stitch> = listOf() // यहाँ parsed stitches load होंगी      override fun onDraw(canvas: Canvas) {         super.onDraw(canvas)         val paint = Paint().apply {             color = Color.BL
