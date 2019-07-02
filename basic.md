## Overview
Here whole documentation is written according to basic sample **(project root >> sample >> basic)**. So, for follow this documentation recommended to use the **basic sample**.

<br/><br/>

## Project Structure
1. root/source directory
   1. **src**: Application Source Directory
      1. **app**: This is the place where you put your own application codes
         1. **config**: All Configurations of the Application, which allow to overwrite the application default configuration
            1. **app-config.tsx**: All types of settings such as 404 page, API common url etc
            2. **url-mapping.tsc**: Here you can specify your all Layouts and Pages
         2. **view**: This is customizable directory you can specify by your own, here we holding all view components and layout.
            1. **layouts**: Many view can belong a Layout, so here we can specify our all layouts.
      2. **artifacts**: This will actually come from framework so if we not **tm-react** core engine developer then we can skip it, for artifacts will cover in separate documentation.
      3. **index**: You may skip it, here specified the Page Manager component.
   2. **public**: public directory, it conventional directory for react application.
   3. **sample**: Added samples for faster coding and understand the application usability.



<br/><br/>

## Layout

**Example Codes**
```ts
import React from 'react';
import TRReactComponent from '../../../artifacts/framework/tr-react-component';

export default class MyLayout extends TRReactComponent<any, any> {

    render() {
        const Component = this.props.component;
        const route = this.props.route;
        return (
            <React.Fragment>
            <p>My layout</p>
            <Component route={route} />
        </React.Fragment>
        );
    }

}
```

**Here**

Layout is a holder of all view which is belong to a Layout, there can be multiple Layout with many pages. You may specify all types of common design in Layout, such as **Header**, **Footer**, **Navigation** etc.

1. **Component**: Here in middle you are seeing a Component Tag which is basically responsible for rendering page, you may change the placement of this Tag.
2. **Route**: This is the route of the page.
3. **TRReactComponent<any, any>** : Here you are seeing the Layout extending **TRReactComponent** for every layout Please follow this convention, it will help you in future, Please don't by pass this extend. Here you are seeing 2 [Generics](https://www.typescriptlang.org/docs/handbook/generics.html) (any, any) in extends, You may Specify first **props**, second will be **state**, for now **any,any** is fine, will discuss later chapter.


<br/><br/>

## Page
**Example Codes**
```ts
import React from 'react';
import TRComponent from '../../artifacts/component/tr-component';
import TRComponentState from '../../artifacts/component/tr-component-state';



export default class MyView extends TRComponent<any, TRComponentState> {
     renderUI() {
        return (
            <React.Fragment>
                <h1>Bismillah to My View</h1>
            </React.Fragment>
        );
    }
}
```

**Here**

Page basically Representation of Specific Implementation which will show inside of a **Layout**. Will clear this concept when we discuss about the **URL Mapping** in our next section

1. **renderUI()**: For render any of view content we have to use **renderUI** because here we implemented lots of work so please don't forgot to use **renderUI**, And don't use only render function of react component.
2. **TRComponent<any, TRComponentState>**: In **tr-react** Page section extends **TRComponent**. The **TRComponent** class encapsulated lots of build in feature, such as API calling, message handling, Loading or session expire handling etc, Please don't by pass this **TRComponent** extend, it will help you lots for faster coding. Here you are seeing 2 [Generics](https://www.typescriptlang.org/docs/handbook/generics.html) (any, TRComponentState) in extends, You may Specify first the **props**, second will be **state**, for now **any,TRComponentState** is fine, will discuss later chapter.


<br/><br/>

## URL Mapping
**Example Codes**
```ts
import TRURLMapping from "../../artifacts/config/tr-url-mapping";
import React from 'react';
import TRLayoutInfoData from "../../artifacts/data/view/tr-layout-info-data";


const MyLayout = React.lazy(() => import('../view/layouts/my-layout'));
const MyView = React.lazy(() => import('../view/my-view'));

export default class URLMapping extends TRURLMapping {

    public getLayoutsAndPages(): Array<TRLayoutInfoData> {
        let pageWithLayout: Array<TRLayoutInfoData> = [];

        let publicLayoutInfo: TRLayoutInfoData = new TRLayoutInfoData();
        publicLayoutInfo.layout = MyLayout
        publicLayoutInfo.addPageInstance("/", MyView);
        pageWithLayout.push(publicLayoutInfo);

        return pageWithLayout
    }

}
```

**Here**

1. **React.lazy** : For split code we are using [React.lazy](https://reactjs.org/docs/code-splitting.html) it will help us to Split our code base which will good approach for mid or large application, **the is recommended.**
2. **TRLayoutInfoData**: Here you have to specify Layout and Pages
   1. **layout**  : Layout Component
   2. **addPageInstance("URL", PageComponent)**: Add the page url like "/", "/dashboard" etc, and PageComponent like MyView, Dashboard etc.