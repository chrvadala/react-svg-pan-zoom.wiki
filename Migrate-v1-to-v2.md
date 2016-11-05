Change `import {Viewer} from 'react-svg-pan-zoom';` with `import {ReactSVGPanZoom} from 'react-svg-pan-zoom';`

Change `<Viewer> </Viewer>` with `<ReactSVGPanZoom> </ReactSVGPanZoom>`

Change `onChange={event => this.setState({value: event.value})}` with `onChangeValue={value => this.setState({value})}`

